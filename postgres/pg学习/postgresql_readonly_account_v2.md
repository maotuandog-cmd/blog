# PostgreSQL 只读账户开通 Runbook（生产级 / 版本感知 / 幂等）

> 适用：PostgreSQL 12 ~ 18（以 `convert` 数据库 `public` schema 为示例）
> 版本：v2.0（替代 v1 初版）
> 原则：先收权、再授权、后验证；全程可回滚；每一步都有验证 SQL 和预期值。

---

## 0. 结论先行

1. 只读账户必须用**双角色**：`readonly`（NOLOGIN，权限载体）+ `read_only`（LOGIN，凭据载体）。
2. **只发 SELECT 是不够的**。PostgreSQL 默认把 `EXECUTE ON FUNCTION`、`USAGE ON SEQUENCE`、`CREATE ON SCHEMA public`（PG15 以下）授给 `PUBLIC`。不收权，账号在 PG14 及更早版本上能建表、能调有副作用的函数、能写库。
3. **默认权限只对"指定 Owner + 指定 Schema + 未来对象"生效**，必须为每一个实际建表角色分别配置。
4. 序列**只给 `SELECT`**，绝不给 `USAGE`/`UPDATE`，否则 `nextval` 会推进序列造成主键跳号。
5. 必须配套**资源治理**（超时、连接数）、**审计**（`log_statement`/`pgaudit`）、**认证加固**（scram-sha-256 + SSL）。
6. 若业务表启用了 **RLS**，非 owner 角色查不到数据会返回 **0 行而不是报错** —— 排查"只读账号查不到数据"类工单第一件事就是查 RLS。
7. `pg_read_all_data`（PG14+）一行搞定，但粒度是**全库全 schema 全表**，含敏感表。**默认不使用**，仅作应急或全库 BI 场景的备选。

---

## 1. 版本差异对照表（先查版本，再选分支）

| 特性 | PG13 及以下 | PG14 | PG15+ | PG16/17/18 |
|---|---|---|---|---|
| `public` schema 对 `PUBLIC` 的 `CREATE` | **默认有** ❌ | **默认有** ❌ | 已收回 ✅ | 已收回 ✅ |
| 函数对 `PUBLIC` 的 `EXECUTE` | 默认有 ❌ | 默认有 ❌ | 默认有 ❌ | 默认有 ❌ |
| 序列对 `PUBLIC` 的 `USAGE` | 默认有 ❌ | 默认有 ❌ | 默认有 ❌ | 默认有 ❌ |
| 表/序列对 `PUBLIC` 的写权限 | 默认无（除非历史误授） | 同左 | 同左 | 同左 |
| `pg_read_all_data` 预定义角色 | 无 | 有 | 有 | 有 |
| 默认密码加密算法 | md5 | scram-sha-256 | scram-sha-256 | scram-sha-256 |
| `GRANT ON ALL TABLES` 覆盖分区父表 | 有限 | 有限 | 较完善 | 较完善 |

> **判定分支**：PG14 及以下 → 必须执行 `REVOKE CREATE ON SCHEMA public FROM PUBLIC`；PG15+ → 建议仍执行（防御纵深，防止未来有人手工放开）。

---

## 2. 风险清单

| # | 风险 | 后果 | 本文档对应动作 |
|---|---|---|---|
| 1 | PG15 以下 `public` schema 对 PUBLIC 有 CREATE | 只读账号可建表/建函数，可造影子表污染下游 | §3.2 步骤 A1 |
| 2 | 函数默认对 PUBLIC 有 EXECUTE | 可调用 `SECURITY DEFINER`（owner=postgres）的函数**以 postgres 权限写数据** | §3.2 步骤 A3 |
| 3 | 序列默认对 PUBLIC 有 USAGE | 可推进序列，导致主键跳号/冲突 | §3.2 步骤 A4 |
| 4 | 历史误授 PUBLIC 表写权限 | 只读账号可写 | §3.2 步骤 A2 |
| 5 | `ALTER DEFAULT PRIVILEGES` 作用域被误解 | 未来表无权限 / 漏配 Owner 导致间歇性"某些表查不到" | §4.3 + §6.2 |
| 6 | 通过其他角色继承到写权限 | ACL 收权失效 | §6.5 角色路径审计 |
| 7 | 无资源治理 | BI 大查询打爆生产 `shared_buffers` / CPU | §5.1 |
| 8 | 无审计 | 无法归因、无法追责 | §5.2 |
| 9 | 明文密码进脚本/工单/版本库 | 凭据泄露 | §5.3 |
| 10 | 表启用 RLS | 非 owner 查询返回 0 行（不报错），误判为"没数据" | §6.4 |
| 11 | `CREATE ROLE` 不幂等 | 重复执行报错 / 半成品状态 | §4.1 DO 块模板 |
| 12 | 生产脚本误操作 | 影响全库 | §3.2 强制"先从库验证 + 变更窗口" |

---

## 3. 前置检查与环境准备

### 3.1 环境与版本

```sql
SELECT version();
SELECT current_setting('password_encryption');
SELECT current_setting('data_directory');
SELECT rolsuper FROM pg_roles WHERE rolname = current_user;   -- 必须是超级用户
```

### 3.2 存量权限快照（变更前必做，用于回滚）

```sql
-- 表级 ACL 快照
SELECT c.relnamespace::regnamespace::text AS schema,
       c.relname, c.relkind,
       array_to_string(c.relacl, ',') AS acl
FROM pg_class c
WHERE c.relnamespace::regnamespace::text NOT IN ('pg_catalog','information_schema')
  AND c.relkind IN ('r','p','v','m','f','S')
ORDER BY 1,2;

-- 函数 ACL 快照
SELECT n.nspname, p.proname, p.oid::regprocedure::text AS signature,
       array_to_string(p.proacl, ',') AS acl
FROM pg_proc p JOIN pg_namespace n ON n.oid = p.pronamespace
WHERE n.nspname NOT IN ('pg_catalog','information_schema')
ORDER BY 1,2;

-- Schema ACL 快照
SELECT nspname, array_to_string(nspacl, ',') AS acl
FROM pg_namespace
WHERE nspname NOT LIKE 'pg\_%' AND nspname <> 'information_schema';

-- 角色成员关系快照
SELECT granted.rolname AS granted_role, member.rolname AS member_role
FROM pg_auth_members m
JOIN pg_roles granted ON granted.oid = m.roleid
JOIN pg_roles member ON member.oid = m.member
ORDER BY 1,2;
```

> 快照建议同时落盘归档（`\copy` 导出 CSV），便于事后审计与回滚。

### 3.3 PUBLIC 写权限排查（决定 A1~A4 是否必需）

```sql
-- 3.3.1 public schema 的 ACL（核心：看 PUBLIC 有没有 U/C）
SELECT nspname, nspacl FROM pg_namespace WHERE nspname = 'public';
-- PG14: {postgres=UC/postgres,=UC/postgres}   → CREATE 在 PUBLIC 上 ❌
-- PG15+: {postgres=UC/postgres,=U/postgres}   → CREATE 已收回 ✅

-- 3.3.2 PUBLIC 对表/序列的非 SELECT 权限
SELECT table_schema, table_name, privilege_type
FROM information_schema.role_table_grants
WHERE grantee = 'PUBLIC' AND privilege_type <> 'SELECT'
  AND table_schema NOT IN ('pg_catalog','information_schema');

-- 3.3.3 PUBLIC 对函数的 EXECUTE（数量统计即可）
SELECT count(*) AS public_execute_functions
FROM pg_proc p JOIN pg_namespace n ON n.oid = p.pronamespace
WHERE n.nspname NOT IN ('pg_catalog','information_schema')
  AND (p.proacl IS NULL OR p.proacl = '{=X/=,postgres=X/postgres}');

-- 3.3.4 PUBLIC 对序列的 USAGE/UPDATE
SELECT sequence_schema, sequence_name, privilege_type
FROM information_schema.role_usage_grants
WHERE grantee = 'PUBLIC' AND object_type = 'SEQUENCE';
```

### 3.4 角色是否已存在

```sql
SELECT rolname, rolinherit, rolcanlogin, rolsuper, rolcreatedb,
       rolcreaterole, rolreplication, rolconnlimit, rolvaliduntil
FROM pg_roles WHERE rolname IN ('readonly','read_only');
```

### 3.5 识别所有可能的建表 Owner（决定 §4.3 要执行几次）

```sql
-- 现有对象 Owner 分布
SELECT n.nspname AS schema, c.relname, pg_get_userbyid(c.relowner) AS owner
FROM pg_class c JOIN pg_namespace n ON n.oid = c.relnamespace
WHERE c.relkind IN ('r','p','v','m') AND n.nspname NOT IN ('pg_catalog','information_schema')
GROUP BY 1,2,3 ORDER BY 1,3;

-- 非 superuser 且非只读的普通业务角色（这些都可能是未来建表者）
SELECT rolname FROM pg_roles
WHERE rolcanlogin AND NOT rolsuper AND rolname NOT IN ('readonly','read_only');
```

---

## 4. 操作步骤

### 4.0 步骤 A：收权 PUBLIC（管理员执行，影响面大 → 先在从库/备库验证 → 走变更窗口）

> ⚠️ 这一步会改变全库所有非超级用户的行为。执行后所有依赖 PUBLIC 写权限/建表权限/函数调用的应用会立刻报错。**必须先在从库验证，并确认应用连接用的账号不是通过 PUBLIC 拿权限。**

```sql
-- A1. 收回 public schema 的 CREATE（PG15 以下必做；PG15+ 建议做）
REVOKE CREATE ON SCHEMA public FROM PUBLIC;

-- A2. 收回 PUBLIC 对表/视图/序列的写权限
REVOKE INSERT, UPDATE, DELETE, TRUNCATE, REFERENCES, TRIGGER
  ON ALL TABLES IN SCHEMA public FROM PUBLIC;
REVOKE ALL ON ALL SEQUENCES IN SCHEMA public FROM PUBLIC;

-- A3. 收回 PUBLIC 对函数的默认执行权（关键）
REVOKE EXECUTE ON ALL FUNCTIONS IN SCHEMA public FROM PUBLIC;

-- A4. 数据库级：PUBLIC 默认有 CONNECT + TEMPORARY，按需收紧
-- REVOKE TEMPORARY ON DATABASE convert FROM PUBLIC;   -- 谨慎：影响所有人建临时表
-- REVOKE CONNECT ON DATABASE convert FROM PUBLIC;       -- 谨慎：需列举例外角色
```

**A3 的后续：逐个放行业务必需函数**

```sql
-- 先看这些函数做了什么，再决定授权
SELECT n.nspname, p.proname, p.oid::regprocedure::text AS signature,
       p.prosecdef AS security_definer,
       pg_get_functiondef(p.oid) AS definition
FROM pg_proc p JOIN pg_namespace n ON n.oid = p.pronamespace
WHERE n.nspname = 'public' AND p.prosecdef;

-- 确认安全后再授权
GRANT EXECUTE ON FUNCTION public.fn_xxx(int, text) TO readonly;
```

> **重点排查 `SECURITY DEFINER` 函数**：这类函数以 owner（通常是 `postgres`）的权限执行。若其中含 INSERT/UPDATE/DELETE，即使只读账号只有 EXECUTE 权限，也等于拿到了写权限 —— 这是"只读账号把数据改了"最常见的真实原因。

### 4.1 步骤 B：创建角色（幂等）

```sql
-- B1. 权限角色：不可登录
DO $$
BEGIN
    IF NOT EXISTS (SELECT 1 FROM pg_roles WHERE rolname = 'readonly') THEN
        CREATE ROLE readonly WITH NOLOGIN NOSUPERUSER NOCREATEDB NOCREATEROLE NOREPLICATION;
        RAISE NOTICE 'role readonly created';
    ELSE
        RAISE NOTICE 'role readonly already exists, skipped';
    END IF;
END $$;

-- B2. 登录用户
DO $$
BEGIN
    IF NOT EXISTS (SELECT 1 FROM pg_roles WHERE rolname = 'read_only') THEN
        CREATE ROLE read_only WITH LOGIN INHERIT NOSUPERUSER NOCREATEDB NOCREATEROLE
            NOREPLICATION CONNECTION LIMIT 20 PASSWORD '<强密码>';
        RAISE NOTICE 'role read_only created';
    ELSE
        ALTER ROLE read_only WITH LOGIN INHERIT NOSUPERUSER NOCREATEDB NOCREATEROLE
            NOREPLICATION CONNECTION LIMIT 20 PASSWORD '<强密码>';
        RAISE NOTICE 'role read_only altered';
    END IF;
END $$;

-- B3. 成员关系
GRANT readonly TO read_only;
```

> **密码策略**：`<强密码>` 由密码管理器生成注入，**不写入变更单正文、工单、版本库**。口令库/工单系统里也不留明文。

### 4.2 步骤 C：数据库与 Schema 权限

```sql
-- C1. 数据库连接（可在目标库之外执行）
GRANT CONNECT ON DATABASE convert TO readonly;

-- 连接到 convert 后执行：
-- C2. Schema USAGE
GRANT USAGE ON SCHEMA public TO readonly;

-- C3. 现有表 / 视图 / 物化视图 / 外部表 的 SELECT
GRANT SELECT ON ALL TABLES IN SCHEMA public TO readonly;

-- C4. 现有序列：只给 SELECT
GRANT SELECT ON ALL SEQUENCES IN SCHEMA public TO readonly;
```

### 4.3 步骤 D：未来对象的默认权限（对每一个建表 Owner 分别执行）

```sql
-- D1. 现有对象 Owner（以 postgres 为例）
ALTER DEFAULT PRIVILEGES FOR ROLE postgres IN SCHEMA public
    GRANT SELECT ON TABLES TO readonly;
ALTER DEFAULT PRIVILEGES FOR ROLE postgres IN SCHEMA public
    GRANT SELECT ON SEQUENCES TO readonly;

-- D2. 未来函数默认不对 PUBLIC 开放（关键，防止新函数带副作用）
ALTER DEFAULT PRIVILEGES FOR ROLE postgres IN SCHEMA public
    REVOKE EXECUTE ON FUNCTIONS FROM PUBLIC;

-- D3. 其他建表 Owner（如 app_user / migration_user）必须逐个补
ALTER DEFAULT PRIVILEGES FOR ROLE app_user IN SCHEMA public
    GRANT SELECT ON TABLES TO readonly;
ALTER DEFAULT PRIVILEGES FOR ROLE app_user IN SCHEMA public
    GRANT SELECT ON SEQUENCES TO readonly;
ALTER DEFAULT PRIVILEGES FOR ROLE app_user IN SCHEMA public
    REVOKE EXECUTE ON FUNCTIONS FROM PUBLIC;

-- D4. 检查所有已生效的默认权限
SELECT pg_get_userbyid(d.defaclrole) AS for_role,
       d.defaclobjtype AS obj_type, d.defaclacl
FROM pg_default_acl d;
```

> **注意**：`ALTER DEFAULT PRIVILEGES` 是 **per-（角色 × Schema）** 生效的，不追溯现有对象，不跨库。想让所有角色未来都自动授权，唯一办法是**统一建表角色**（推荐：所有应用用同一 owner 建表，默认权限只配一次）。

### 4.4 步骤 E：多 Schema 扩展

```sql
GRANT USAGE   ON SCHEMA reporting TO readonly;
GRANT SELECT  ON ALL TABLES   IN SCHEMA reporting TO readonly;
GRANT SELECT  ON ALL SEQUENCES IN SCHEMA reporting TO readonly;

ALTER DEFAULT PRIVILEGES FOR ROLE postgres IN SCHEMA reporting
    GRANT SELECT ON TABLES TO readonly;
ALTER DEFAULT PRIVILEGES FOR ROLE postgres IN SCHEMA reporting
    GRANT SELECT ON SEQUENCES TO readonly;
ALTER DEFAULT PRIVILEGES FOR ROLE postgres IN SCHEMA reporting
    REVOKE EXECUTE ON FUNCTIONS FROM PUBLIC;
```

> **更好的做法**：新建专用 schema `app`，把业务对象全部迁进去，`public` 只保留扩展（pgcrypto、pg_stat_statements 等）。权限在 `app` 内自闭环，`public` 保持干净。

---

## 5. 加固与治理

### 5.1 资源治理（BI/报表账号必做，否则一次大查询就打爆生产）

```sql
ALTER ROLE read_only SET default_transaction_read_only = on;
ALTER ROLE read_only SET statement_timeout = '30s';
ALTER ROLE read_only SET idle_in_transaction_session_timeout = '60s';
ALTER ROLE read_only SET lock_timeout = '10s';
ALTER ROLE read_only SET search_path = public;
ALTER ROLE read_only CONNECTION LIMIT 20;
```

| 参数 | 建议值 | 说明 |
|---|---|---|
| `statement_timeout` | 30s~120s | BI 大查询可能需放宽，但必须有上限 |
| `idle_in_transaction_session_timeout` | 60s | 防止只读账号占着事务快照不释放，拖垮 vacuum |
| `lock_timeout` | 10s | 避免只读账号被锁等待拖长 |
| `CONNECTION LIMIT` | 依容量定 | 防止 BI 工具一次开 100 连接 |

### 5.2 审计

```sql
-- 角色级：记录该账号的所有 SQL
ALTER ROLE read_only SET log_statement = 'all';

-- 全局级（需 reload）：慢查询 + 长事务
-- ALTER SYSTEM SET log_min_duration_statement = 500;
-- ALTER SYSTEM SET log_min_statement = 'ddl';
-- ALTER SYSTEM SET log_lock_waits = on;
-- ALTER SYSTEM SET deadlock_timeout = '1s';
SELECT pg_reload_conf();
```

- 需要**行级**审计（谁改了哪一行）→ 启用 `pgaudit` 扩展。
- 账号必须**专用**，禁止与人的账号共用，否则无法归因。

### 5.3 认证加固

```sql
-- 确认加密算法（PG14+ 应为 scram-sha-256）
SHOW password_encryption;

-- 轮换有效期（可选，按公司策略）
ALTER ROLE read_only VALID UNTIL '2026-12-31 23:59:59+08';
```

```bash
# pg_hba.conf —— 强制 SSL + 限定来源 + 指定认证方式
hostssl  convert  read_only  10.20.0.0/16   scram-sha-256
```

```bash
# 加载
psql -c "SELECT pg_reload_conf()"
```

### 5.4 备选方案：pg_read_all_data（PG14+，粒度粗，默认不推荐）

```sql
GRANT pg_read_all_data TO read_only;
```

| 维度 | 评价 |
|---|---|
| 覆盖面 | **全库所有 schema 的所有表**（含 pg_catalog 可见部分） |
| 收窄能力 | ❌ 无法按 schema/表收窄 |
| 敏感表 | ❌ 包含用户表、审计表、配置表 |
| 可用性 | ✅ 一行搞定，零维护成本 |
| 适用场景 | 应急排障、全库 BI 只读、临时数据抽取 |
| 不适用 | 生产常规只读账号 |

**建议：生产常规账号走本文档的细粒度方案；`pg_read_all_data` 仅作应急备选。**

---

## 6. 验证

### 6.1 角色属性

```sql
SELECT rolname, rolinherit, rolcanlogin, rolsuper, rolcreatedb,
       rolcreaterole, rolreplication, rolconnlimit, rolvaliduntil
FROM pg_roles WHERE rolname IN ('readonly','read_only');
```

**预期**：
- `readonly`：`rolcanlogin = false`
- `read_only`：`rolcanlogin = true`、`rolinherit = true`、`rolconnlimit = 20`
- 两者：`rolsuper = false`、`rolcreatedb = false`、`rolcreaterole = false`

### 6.2 成员关系

```sql
SELECT granted.rolname AS granted_role, member.rolname AS member_role,
       m.admin_option
FROM pg_auth_members m
JOIN pg_roles granted ON granted.oid = m.roleid
JOIN pg_roles member ON member.oid = m.member
WHERE member.rolname = 'read_only';
```

**预期**：一行，`granted_role = readonly`，`member_role = read_only`，`admin_option = false`。

### 6.3 现有表 SELECT 权限

```sql
SELECT table_schema, table_name,
       has_table_privilege('read_only', format('%I.%I', table_schema, table_name), 'SELECT')  AS can_select,
       has_table_privilege('read_only', format('%I.%I', table_schema, table_name), 'INSERT')  AS can_insert,
       has_table_privilege('read_only', format('%I.%I', table_schema, table_name), 'UPDATE')  AS can_update,
       has_table_privilege('read_only', format('%I.%I', table_schema, table_name), 'DELETE')  AS can_delete
FROM information_schema.tables
WHERE table_schema = 'public'
ORDER BY table_name;
```

**预期**：`can_select = true`；`can_insert / can_update / can_delete` **全部为 false**。

### 6.4 RLS 与 policy 检查（"查不到数据"排查第一步）

```sql
-- 6.4.1 哪些表开了 RLS
SELECT n.nspname AS schema, c.relname, c.relrowsecurity, c.relforcerowsecurity
FROM pg_class c JOIN pg_namespace n ON n.oid = c.relnamespace
WHERE c.relrowsecurity AND n.nspname = 'public'
ORDER BY 2;

-- 6.4.2 policy 覆盖了哪些角色
SELECT schemaname, tablename, policyname, permissive, roles::text, cmd, qual, with_check
FROM pg_policies WHERE schemaname = 'public' ORDER BY tablename, policyname;
```

**判定**：若表开了 RLS 且没有任何 policy 的 `roles` 覆盖 `readonly`/`PUBLIC`，则该表对 `read_only` **返回 0 行（不报错）**。修法二选一：
1. 补一条 `PERMISSIVE` policy 覆盖 `readonly`；
2. 把该表 Owner 的只读视图直接 `GRANT SELECT` 给 `readonly`（视图默认绕过 RLS，除非 `security_invoker`）。

### 6.5 角色权限路径审计（防止通过继承拿到写权限）

```sql
-- 6.5.1 read_only 的直接成员/被成员关系
WITH RECURSIVE inherited AS (
    SELECT r.oid, r.rolname, 0 AS depth
    FROM pg_roles r WHERE r.rolname = 'read_only'
  UNION ALL
    SELECT m.roleid, gr.rolname, i.depth + 1
    FROM inherited i
    JOIN pg_auth_members m ON m.member = i.oid
    JOIN pg_roles gr ON gr.oid = m.roleid
)
SELECT * FROM inherited ORDER BY depth;

-- 6.5.2 最终判定：该账号到底能不能写
SELECT has_table_privilege('read_only', 'public.<任意业务表>', 'INSERT') AS can_insert,
       has_table_privilege('read_only', 'public.<任意业务表>', 'UPDATE') AS can_update,
       has_table_privilege('read_only', 'public.<任意业务表>', 'DELETE') AS can_delete,
       has_schema_privilege('read_only', 'public', 'CREATE')          AS can_create_in_public,
       has_database_privilege('read_only', 'convert', 'TEMP')          AS can_temp_table;
```

**预期**：全部 `false`。这是最终裁决 —— `has_*_privilege` 会把所有继承路径和 PUBLIC 都算进去。

### 6.6 真实登录测试（必须做，不能只靠 SQL 推断）

```bash
psql "host=<地址> port=5432 user=read_only dbname=convert sslmode=require"
```

```sql
-- 6.6.1 读 —— 应成功
SELECT current_user, session_user, current_setting('default_transaction_read_only');
SELECT * FROM public.<测试表> LIMIT 10;

-- 6.6.2 写 —— 应失败：permission denied for table
INSERT INTO public.<测试表> DEFAULT VALUES;

-- 6.6.3 改 —— 应失败
UPDATE public.<测试表> SET <字段> = <值>;

-- 6.6.4 删 —— 应失败
DELETE FROM public.<测试表> WHERE false;

-- 6.6.5 建表 —— 应失败（PG14 及以下若收权了 §4.0 A1 则失败）
CREATE TABLE public.should_fail(i int);

-- 6.6.6 建函数 —— 应失败
CREATE FUNCTION public.should_fail() RETURNS int AS $$ SELECT 1 $$ LANGUAGE sql;

-- 6.6.7 调函数 —— 视 §4.0 A3 收权结果；SECURITY DEFINER 函数必须失败
SELECT public.<有副作用的函数>();
```

### 6.7 未来对象测试

由**已配置默认权限的 Owner** 创建：

```sql
-- 由 postgres 执行
CREATE TABLE public.test_readonly_future (
    id BIGSERIAL PRIMARY KEY,
    name VARCHAR(100)
);
```

用 `read_only` 查询：

```sql
SELECT * FROM public.test_readonly_future;         -- 应有数据
SELECT currval('public.test_readonly_future_id_seq');  -- 应报权限错误（未授予 USAGE）
```

**失败排查顺序**：
1. 该表 Owner 是否已配置 `ALTER DEFAULT PRIVILEGES`？
2. `ALTER DEFAULT PRIVILEGES` 是否带了正确的 `IN SCHEMA`？
3. 是否在同一个数据库里执行？
4. 表是不是在 Owner 执行前就创建好了（默认权限不追溯）？

### 6.8 权限总览快照（用于巡检留档）

```sql
SELECT
  (SELECT count(*) FROM pg_class c JOIN pg_namespace n ON n.oid=c.relnamespace
    WHERE n.nspname='public' AND c.relkind IN ('r','p','v','m')
      AND has_table_privilege('read_only', c.oid, 'SELECT'))          AS tables_selectable,
  (SELECT count(*) FROM pg_class c JOIN pg_namespace n ON n.oid=c.relnamespace
    WHERE n.nspname='public' AND c.relkind IN ('r','p','v','m')
      AND (has_table_privilege('read_only', c.oid, 'INSERT')
        OR has_table_privilege('read_only', c.oid, 'UPDATE')
        OR has_table_privilege('read_only', c.oid, 'DELETE')))        AS tables_writable,
  (SELECT count(*) FROM pg_namespace n
    WHERE n.nspname NOT IN ('pg_catalog','information_schema')
      AND has_schema_privilege('read_only', n.oid, 'CREATE'))         AS schemas_creatable;
```

**预期**：`tables_selectable > 0`，`tables_writable = 0`，`schemas_creatable = 0`。

---

## 7. 完整可执行脚本（按实际修改后整段执行）

> ⚠️ 步骤 A 独立提交、走变更窗口；步骤 B~E 在 A 完成后执行。

```sql
-- ============ 阶段 A：收权 PUBLIC（管理员；先从库验证）============
REVOKE CREATE ON SCHEMA public FROM PUBLIC;
REVOKE INSERT, UPDATE, DELETE, TRUNCATE, REFERENCES, TRIGGER
  ON ALL TABLES IN SCHEMA public FROM PUBLIC;
REVOKE ALL ON ALL SEQUENCES IN SCHEMA public FROM PUBLIC;
REVOKE EXECUTE ON ALL FUNCTIONS IN SCHEMA public FROM PUBLIC;

-- ============ 阶段 B：角色（幂等）============
DO $$
BEGIN
    IF NOT EXISTS (SELECT 1 FROM pg_roles WHERE rolname='readonly') THEN
        CREATE ROLE readonly WITH NOLOGIN NOSUPERUSER NOCREATEDB NOCREATEROLE NOREPLICATION;
    END IF;
    IF NOT EXISTS (SELECT 1 FROM pg_roles WHERE rolname='read_only') THEN
        CREATE ROLE read_only WITH LOGIN INHERIT NOSUPERUSER NOCREATEDB NOCREATEROLE
            NOREPLICATION CONNECTION LIMIT 20 PASSWORD '<强密码>';
    ELSE
        ALTER ROLE read_only WITH LOGIN INHERIT NOSUPERUSER NOCREATEDB NOCREATEROLE
            NOREPLICATION CONNECTION LIMIT 20 PASSWORD '<强密码>';
    END IF;
END $$;
GRANT readonly TO read_only;

-- ============ 阶段 C：数据库与 Schema ============
GRANT CONNECT ON DATABASE convert TO readonly;
-- 以下在 convert 库内执行
GRANT USAGE   ON SCHEMA public TO readonly;
GRANT SELECT  ON ALL TABLES   IN SCHEMA public TO readonly;
GRANT SELECT  ON ALL SEQUENCES IN SCHEMA public TO readonly;

-- ============ 阶段 D：未来对象（每个建表 Owner 都要执行）============
ALTER DEFAULT PRIVILEGES FOR ROLE postgres IN SCHEMA public GRANT SELECT ON TABLES TO readonly;
ALTER DEFAULT PRIVILEGES FOR ROLE postgres IN SCHEMA public GRANT SELECT ON SEQUENCES TO readonly;
ALTER DEFAULT PRIVILEGES FOR ROLE postgres IN SCHEMA public REVOKE EXECUTE ON FUNCTIONS FROM PUBLIC;

-- ============ 阶段 E：会话加固 ============
ALTER ROLE read_only SET default_transaction_read_only = on;
ALTER ROLE read_only SET statement_timeout = '30s';
ALTER ROLE read_only SET idle_in_transaction_session_timeout = '60s';
ALTER ROLE read_only SET lock_timeout = '10s';
ALTER ROLE read_only SET search_path = public;
ALTER ROLE read_only SET log_statement = 'all';
-- ALTER ROLE read_only VALID UNTIL '2026-12-31 23:59:59+08';
```

---

## 8. 巡检项（建议每月 / 变更后执行）

```sql
-- 巡检 1：只读账号是否被写权限污染
SELECT has_table_privilege('read_only','public.<表>','INSERT') AS can_insert,
       has_table_privilege('read_only','public.<表>','UPDATE') AS can_update,
       has_table_privilege('read_only','public.<表>','DELETE') AS can_delete;

-- 巡检 2：全库范围统计（只读账号可写对象数应为 0）
SELECT count(*) FROM pg_class c JOIN pg_namespace n ON n.oid=c.relnamespace
WHERE n.nspname NOT IN ('pg_catalog','information_schema')
  AND c.relkind IN ('r','p','v','m')
  AND (has_table_privilege('read_only', c.oid, 'INSERT')
    OR has_table_privilege('read_only', c.oid, 'UPDATE')
    OR has_table_privilege('read_only', c.oid, 'DELETE'));

-- 巡检 3：只读账号能 CREATE 的 schema 数（应为 0）
SELECT count(*) FROM pg_namespace n
WHERE n.nspname NOT IN ('pg_catalog','information_schema')
  AND has_schema_privilege('read_only', n.oid, 'CREATE');

-- 巡检 4：PUBLIC 是否又被放开了写权限
SELECT table_schema, table_name, privilege_type
FROM information_schema.role_table_grants
WHERE grantee='PUBLIC' AND privilege_type<>'SELECT'
  AND table_schema NOT IN ('pg_catalog','information_schema');

-- 巡检 5：新出现的 SECURITY DEFINER 函数（高危）
SELECT n.nspname, p.proname, p.oid::regprocedure::text AS signature, p.proowner::regrole::text AS owner
FROM pg_proc p JOIN pg_namespace n ON n.oid=p.pronamespace
WHERE n.nspname NOT IN ('pg_catalog','information_schema') AND p.prosecdef;

-- 巡检 6：新增的默认权限条目
SELECT pg_get_userbyid(defaclrole) AS for_role, defaclobjtype, defaclacl FROM pg_default_acl;
```

---

## 9. 权限回收与回滚

```sql
-- 9.1 撤销成员关系（账号即刻失效）
REVOKE readonly FROM read_only;

-- 9.2 禁用登录（保留权限与审计痕迹）
ALTER ROLE read_only NOLOGIN;

-- 9.3 回收具体对象权限
REVOKE SELECT ON ALL TABLES IN SCHEMA public FROM readonly;
REVOKE USAGE ON SCHEMA public FROM readonly;
REVOKE CONNECT ON DATABASE convert FROM readonly;

-- 9.4 回滚 §4.0 的 PUBLIC 收权（用 §3.2 快照里的原始 ACL）
-- ALTER SCHEMA public OWNER TO postgres;
-- GRANT CREATE, USAGE ON SCHEMA public TO PUBLIC;   -- 恢复到收权前（不推荐长期保留）

-- 9.5 删除角色（先查依赖）
SELECT oid::regclass FROM pg_class WHERE relowner = 'read_only'::regrole;
SELECT oid::regprocedure FROM pg_proc WHERE proowner = 'read_only'::regrole;
DROP ROLE read_only;
DROP ROLE readonly;
```

> **注意**：PostgreSQL 权限是**累加**的。REVOKE 某一个角色的权限，未必能消除来自其他角色成员关系或 PUBLIC 的权限。回滚后必须用 §6.5 / §8 的 `has_*_privilege` 重新验证。

---

## 10. 常见故障速查

| 现象 | 根因 | 处理 |
|---|---|---|
| 只读账号查不到数据，**无报错** | 表启用了 RLS，无匹配 policy | §6.4，补 policy 或改授视图 |
| 只读账号查不到**某几张新表** | 该表 Owner 未配 `ALTER DEFAULT PRIVILEGES` | §4.3 补配该 Owner，或统一建表角色 |
| 只读账号**能建表** | PG14 以下 PUBLIC 有 `public` 的 CREATE | §4.0 A1 `REVOKE CREATE ... FROM PUBLIC` |
| 只读账号**能改数据** | 调了 `SECURITY DEFINER` 函数；或历史 PUBLIC 表写权限 | §4.0 A2/A3 + §6.5.2 |
| 只读账号**能推进序列** | 授了 `USAGE`/`UPDATE` on sequence | 只保留 `SELECT` |
| 报表查询把库打满 | 无 `statement_timeout` / 连接数上限 | §5.1 |
| `CREATE ROLE` 报错 "already exists" | 脚本非幂等 | §4.1 DO 块模板 |
| 默认权限在别的库不生效 | 默认权限是 per-库 的 | 在目标库内执行 |
| 应用连接报错 permission denied（收权后） | 应用账号依赖 PUBLIC 权限 | 用显式 GRANT 替代，或回滚该对象收权 |

---

## 11. 交付检查清单

- [ ] 已确认 PostgreSQL 版本并据此选择分支（§1）
- [ ] 已完成 §3.2 权限快照并归档
- [ ] 阶段 A 已在**从库/备库**验证通过
- [ ] 阶段 A 已在变更窗口执行，监控无异常
- [ ] 所有实际建表 Owner 均已配置默认权限（§4.3）
- [ ] 已审核 `SECURITY DEFINER` 函数清单
- [ ] `pg_hba.conf` 已配置 `hostssl ... scram-sha-256`
- [ ] `password_encryption` 确认为 scram-sha-256（PG14+）
- [ ] 已用**真实登录账号**完成读成功 / 写失败 / 建表失败测试（§6.6）
- [ ] 已完成未来对象测试（§6.7）
- [ ] §6.5.2 权限路径审计全部为 false
- [ ] 密码由密码管理器注入，未进入工单正文与版本库
- [ ] 巡检 SQL 已加入月度例行
- [ ] 已写入回滚步骤（§9）并指定回滚责任人

---

*本文档基于 PostgreSQL 官方权限模型与 PG12–PG18 实测行为编写。生产执行前请在从库验证并走变更流程。*
