# CI 失败 Issue / OCR 问题与原因整理

> 仓库：`maotuandog/dcp` @ `V5.0.14`  
> 环境：Forgejo + Woodpecker + Harbor；Forgejo DB = Postgres `192.168.22.24:54320` / `gitea`  
> 相关：[[Woodpecker DCP 扫描审核打包流水线]] · [[Open-Code-Review-OCR-能力边界]]

---

## 一、总览

| # | 现象 | 根因（摘要） | 处理 |
|---|------|--------------|------|
| 1 | Forgejo Issue 正文是空壳（只有元信息 + 空 Trivy） | 只抽 CVE，未抽 Secret；失败标记未落盘 | `build-issue-body.sh` + 先写 `ci-fail-step.txt` |
| 2 | Issue 失败来源显示「未知」 | `set -e` 在写标记前退出 | 步骤开始先写标记，成功再删 |
| 3 | OCR 报父提交不可见 | Woodpecker 浅克隆 | `git fetch --deepen=30` |
| 4 | Issue 原因含糊（#8） | 只截 OCR 长文开头；具体在 `existing_code` | 按「问题+代码」重排正文 |
| 5 | 本机 curl Forgejo 502 | 走了 `http_proxy=127.0.0.1:7897` | `curl --noproxy '*'` / `NO_PROXY` |
| 6 | 空提交 OCR 很快通过 | diff 几乎为空，无 high | 属预期；要验门禁需带问题代码 |

---

## 二、问题与原因（明细）

### 1. Issue 写不出真实失败原因（空 Trivy 块）

**现象**  
Postgres `issue` 中早期 CI Issue（如 #1–#4）只有仓库/分支/Commit，Trivy 代码块为空。

**原因**

1. `create-issue-on-failure` 只解析 `.Results[].Vulnerabilities[]`，Trivy 还开了 `secret`，密钥命中在 `.Results[].Secrets[]`，抽空仍失败。  
2. 内联脚本未复用 `scripts/ci/*`，逻辑不完整。  
3. 失败步骤未稳定留下「失败来源」与 stderr。

**处理**  
新增/使用 `scripts/ci/build-issue-body.sh`，汇总 CVE、Secret、OCR、stderr；`create-forgejo-issue.sh` 建 Issue。

---

### 2. 失败来源为「未知」，报告却几乎为空

**现象**  
Issue #5：来源「未知」，Trivy Results=0，只有空 Metadata。

**原因**

1. 首段 `trivy ... --output` 若非 0 退出，`set -e` 直接结束，**没写到** `ci-fail-step.txt`。  
2. 当时 DB 下载/扫描过程的真实报错在 stderr，未进 Issue。  
3. 后续曾出现「Trivy 已通过但报告 Results 为空」——对当前树语言包为 0 时可能无 Results，属扫描结果形态问题，与「空壳 Issue」不同。

**处理**  
失败路径先写 `ci-fail-step.txt`；捕获 `trivy-stderr.txt` / `ocr-stderr.txt` 写入 Issue 附录。

---

### 3. OCR 失败：父提交不在 Git 历史中

**现象**  
Issue #6/#7：`ocr-review:exit-1`，stderr：

```text
comparison parent ... is not visible in Git history; deepen the clone before reviewing this commit
```

**原因**  
Woodpecker 默认**浅克隆**；`ocr review --from HEAD~1 --to HEAD` 需要父提交。

**处理**  
OCR 步骤增加 `git fetch --deepen=30`（或 `--unshallow`）。加深后流水线 #16 等可跑通。

---

### 4. Issue #8 原因「不明确」

**现象**  
主文是「fixture 进树会破坏 CI / 未排除路径…」，看不出硬编码、`eval`、SQL 拼接。

**原因**

1. Issue 用 `content` 截断前 240 字，**元叙事在前**，具体缺陷在后。  
2. OCR JSON **其实已有** `existing_code`、行号、category；`eval`/SQL 多为 **medium**，当时只展示 high，且 high 条目也被截成含糊开头。  
3. `--audience agent` 评论偏流程分析。

**处理**

1. `build-issue-body.sh` 改为：**文件:行号 + 一句话问题 + 代码**；用 `existing_code`/关键词归类（硬编码、eval、SQL…）。  
2. medium 一并列出作参考；门禁仍只卡 high/critical/error。  
3. OCR 改为 `--audience human`；git/`Results written` 噪声不进主因。

---

### 5. 本机访问 Forgejo「502」

**现象**  
宿主机 `curl http://127.0.0.1:3000` / `192.168.22.24:3000` 报 502；容器内正常。

**原因**  
环境变量 `http_proxy=http://127.0.0.1:7897`，本机请求被代理劫持后失败。

**处理**  
内网访问加 `--noproxy '*'` 或清空代理；建 Issue 的 curl 同样加 `--noproxy '*'`。

---

### 6. 专测 OCR（SKIP_TRIVY）与空提交重跑

**现象**  
- #17：`SKIP_TRIVY=true` + 故意不安全样例 → OCR 2 条 high → Issue #8（格式旧）。  
- #19：空提交重跑 OCR → 全绿（Trivy 跳过、OCR 通过、已打包）。

**原因**  
空提交几乎无 diff，OCR 无门禁级发现属预期。

**开关**  
`/opt/cicd/.env` 中 `CI_SKIP_TRIVY`，经 Compose 注入 `WOODPECKER_ENVIRONMENT` 的 `SKIP_TRIVY`。测完应改回 `false` 并 recreate server/agent。

---

## 三、流水线与 Issue 对照（节选）

| 流水线 | Commit | 结果 | 说明 |
|--------|--------|------|------|
| #12 | a7730e5 | 失败 | 开始有结构，来源仍未知 |
| #14–#15 | 93c054e / 53fa0bc | 失败 | 浅克隆导致 OCR 失败（原因已写清） |
| #16 | 7d97ac8 | 成功 | deepen 后 OCR+打包通过 |
| #17 | 5c65b55 | 失败 | SKIP_TRIVY + smoke；Issue #8 含糊 |
| #19 | 4d08bac | 成功 | 空提交重跑 OCR |

---

## 四、经验结论

1. **Issue 必须展示结构化字段**（CVE/Secret/`existing_code`），不能只截模型长文开头。  
2. **浅克隆与 OCR diff 审阅冲突**，CI 里必须 deepen。  
3. **Trivy ≠ OCR**：CVE/密钥靠 Trivy；语义缺陷靠 OCR；二者不可互相替代。  
4. **排障查 Forgejo 数据用 Postgres `gitea`**，与 Obsidian 记载一致；注意本机代理勿干扰内网 API。  
5. **专测用 `SKIP_TRIVY`，测完务必改回**，避免生产漏扫。
