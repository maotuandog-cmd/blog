# Open Code Review（OCR）能做什么 / 不能做什么

> 环境：`maotuandog/dcp` @ `V5.0.14` + Woodpecker  
> 实测：流水线 **#17**（`SKIP_TRIVY=true`），Issue **#8**  
> 相关：[[Woodpecker DCP 扫描审核打包流水线]] · [[Forgejo-Woodpecker 配置与使用说明]]

---

## 一、本次专测结论（#17）

| 项 | 结果 |
|----|------|
| `SKIP_TRIVY=true` | `trivy-scan` 约 0s 成功跳过 |
| OCR | 对 `scripts/ci/ocr-smoke-bad.js` 检出 **2** 条 `high` |
| Issue | 失败来源 `ocr-review:high-findings`，正文含文件/行号/摘要 |
| 打包 | 审核失败 → `build-images` 跳过（符合门禁设计） |

OCR 配置（宿主，勿提交 Git）：`/opt/cicd/secrets/ocr.env`  
当前模型侧：`OCR_LLM_MODEL=MiniMax-M3`（OpenAI/Anthropic 兼容端点）。

---

## 二、OCR 可以做

1. **审 Git 改动（本流水线主路径）**  
   - `ocr review --from HEAD~1 --to HEAD`（浅克隆需 `git fetch --deepen`）  
   - 输出 JSON（`ocr-report.json`），可按 severity 门禁  
2. **行级评论**  
   - 能给出文件路径、大致行号、问题说明（Issue #8 已验证）  
3. **结合仓库上下文推理**  
   - 实测不只报 `eval`/硬编码密码字面，还会联系 `.woodpecker.yml` 说明「样例进树会反复阻断 CI」  
4. **其它官方能力（本流水线未全开）**  
   - `ocr scan`：按目录/全仓审文件（无有效 diff 时）  
   - 自定义 Review Rules、会话 resume、多模型 Provider  
5. **适合抓的问题类型（建议级）**  
   - 明显不安全用法、密钥硬编码、SQL 拼接、逻辑/可维护性坏味道  
   - 与「本次 diff」相关的回归风险提示  

---

## 三、OCR 不能做 / 不宜指望

1. **不能替代 Trivy**  
   - 不做依赖 CVE 库扫描、不做系统化密钥规则扫描  
   - 安全基线仍靠 `trivy-scan`（或等价工具）  
2. **不能替代编译 / 单测 / 集成测试**  
   - 不证明可构建、可运行、接口契约正确  
3. **会漏报（偏 Precision）**  
   - 官方基准：相对通用 Agent，Recall 更低、误报更少  
   - **不能**当作唯一合入标准  
4. **依赖外网 LLM**  
   - Token/网络/配额异常 → 整步失败（Issue 应带 stderr）  
5. **本流水线范围很窄**  
   - 默认只看 **最近一次提交** 的 diff，不是全仓审计  
   - 大二进制、巨型生成物、无关资源树：贵、慢或几乎无业务信号  
6. **输出需人工确认**  
   - 评论可能偏「流程/门禁影响」而非经典 CWE 标签  
   - severity 命名与阈值需用 jq 对齐（当前：`high|critical|error`）  
7. **环境约束**  
   - 需要 Git 历史（浅克隆必须 deepen）  
   - 需要仓库信任 Volumes 以挂载 `ocr.env`  

---

## 四、与 Trivy 的分工

```text
Trivy     → 依赖 CVE + Secret 规则（确定性扫描）
OCR       → AI 对「代码改动」做语义评审
Issue     → 任一门禁失败时写清真实原因
打包      → 仅两者都通过后推 Harbor
```

测试开关（`/opt/cicd/.env`）：

```bash
CI_SKIP_TRIVY=true   # 专测 OCR；测完改 false 并 recreate woodpecker-server
```

Compose 注入：`WOODPECKER_ENVIRONMENT=...,SKIP_TRIVY:${CI_SKIP_TRIVY:-false}`

---

## 五、运维提示

1. 改 `ocr.env` 后无需改 Git，下次流水线即生效。  
2. 查 Issue 正文用 Postgres：`192.168.22.24:54320` / 库 `gitea` / 表 `issue`。  
3. 专测样例勿长期留在业务树；测完删除或移出扫描路径。  
