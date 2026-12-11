# Woodpecker DCP：安全扫描 → 代码审核 → 打包

> 仓库：`maotuandog/dcp` @ `V5.0.14`  
> 相关：[[Woodpecker DCP 流水线配置与打包原理]] · [[DCP V5.0.14 镜像打包说明]]

---

## 流水线顺序

```text
trivy-scan  →  ocr-review  →  build-images（仅 success）
                 ↓ failure
         create-issue-on-failure（Forgejo Issue）
```

| 步骤 | 工具 | 作用 |
|------|------|------|
| `trivy-scan` | Trivy | 依赖 CVE + 密钥泄露；HIGH/CRITICAL 失败 |
| `ocr-review` | Open Code Review (`ocr`) | AI 代码审核；高危发现失败 |
| `create-issue-on-failure` | Forgejo API | 扫描/审核失败时建 Issue（正文含真实原因） |
| `build-images` | `build.sh` + Harbor | **仅前面全通过**才打包并推 `jpsoft` |

### 失败 Issue 正文

由 `scripts/ci/build-issue-body.sh` 生成，必须包含：

- 失败来源（`ci-fail-step.txt`：如 `trivy-scan` / `ocr-review:high-findings`）
- Trivy：HIGH/CRITICAL **漏洞 + Secret**（不再只抽 CVE）
- OCR：文件:行号 + 一句话问题 + 代码片段（具体缺陷，非流水线元叙事）
- 若结构化解析为空：附原始报告片段，避免空壳 Issue

验收可查 Postgres：`gitea.issue`（`192.168.22.24:54320`）。

### 测试：跳过安全扫描

宿主 `/opt/cicd/.env` 设 `CI_SKIP_TRIVY=true`，再 `docker compose up -d --force-recreate woodpecker-server`。  
测完改回 `false` 并重建。OCR 能力说明见 [[Open-Code-Review-OCR-能力边界]]。

---

## 必配凭据

### 1. Forgejo Token（建 Issue）

已在 `/opt/cicd`：`WOODPECKER_ENVIRONMENT=FORGEJO_TOKEN:...`

### 2. OCR 大模型（代码审核）

编辑（**不要提交 Git**）：

```bash
sudoedit /opt/cicd/secrets/ocr.env
```

示例（阿里云百炼 OpenAI 兼容）：

```env
OCR_LLM_URL=https://dashscope.aliyuncs.com/compatible-mode/v1
OCR_LLM_TOKEN=sk-你的Key
OCR_LLM_MODEL=qwen-plus
```

流水线通过 Volumes 只读挂载该文件。未填 Token 时 OCR 步骤会失败并触发建 Issue。

---

## 行为说明

1. **push / PR / tag / manual** 到 `V5.0.14` 触发。
2. Trivy 先写 `trivy-report.json`，再以 `--exit-code 1` 卡高危。
3. OCR 审查 `HEAD~1..HEAD`（无父提交则审当前 commit）。
4. 任一步失败 → `create-issue-on-failure` 调 Forgejo API。
5. 全绿 → `build.sh` 打 `aif_nginx_dcp` / `aif_dcp` 并推 Harbor。

---

## 与「只有打包」版的差异

旧流水线只有 `build-images`。  
现版在打包前强制安全与审核门禁；未通过不会推镜像。
