# sre-lab

用免費工具在本機從零打造 SRE 環境：服務 → 容器 → CI → IaC → 監控 → GitOps。

## Roadmap

| Stage | 內容 | 狀態 |
|---|---|---|
| 1 | FastAPI 服務（`/health`、`/metrics`、可注入故障的 `/work`） | ✅ |
| 2 | Docker 化（multi-stage、非 root） | ✅ |
| 3 | CI（GitHub Actions → GHCR） | ✅ |
| 4 | Terraform 建 kind 叢集並部署 | ✅ |
| 5 | Prometheus / Grafana、SLO、燃燒率告警 | ✅ |
| 6 | Helm + ArgoCD GitOps、HPA | ⬜ |
| 7 | 壓測、故障演練、postmortem | ⬜ |

## 快速開始

```bash
uv venv --python 3.12 && source .venv/bin/activate
uv pip install -r app/requirements.txt -r requirements-dev.txt
python -m pytest -q
uvicorn app.main:app --reload
```

| 端點 | 用途 |
|---|---|
| `/` | 版本資訊 |
| `/health` | 健康檢查 |
| `/metrics` | Prometheus 指標 |
| `/work` | 模擬工作；用 `ERROR_RATE`、`MAX_DELAY` 注入錯誤與延遲 |

---

## Stage 2：Docker 化

| Image | 磁碟 | 傳輸 |
|---|---|---|
| 單階段 `python:3.12` | 1.65 GB | 427 MB |
| multi-stage `python:3.12-slim` | **203 MB** | **49.1 MB** |

- 體積縮小約 88%（slim 基底 + 建置暫存不進最終 image）
- 非 root（UID 10001）執行
- `HEALTHCHECK` 定期打 `/health`
- 調整 COPY 順序：只改程式碼不用重裝套件

## Stage 3：CI

- push / PR → ruff + pytest；main 測試通過才建 image 推 GHCR
- tag：`latest` + commit SHA，可精準回滾
- 用 `GITHUB_TOKEN` 登入 GHCR，不存密碼
- `main` 有 Ruleset 保護：必須走 PR 且 `test` 通過

![PR 因測試失敗被擋下](docs/images/pr-blocked.png)

## Stage 4：Terraform + kind

- 1 control-plane + 1 worker；Deployment 含 probe 與 resource limits
- 一鍵重建：destroy → apply 約 55 秒（首次 3～5 分鐘）
- Drift 偵測：手動 scale 後 `plan` 抓到 `replicas 1 -> 3` 並改回
- `plan -out` 確保套用的就是審過的計畫；lock 檔納入版控
- CI 加 `terraform fmt -check` + `validate`

## Stage 5：監控與 SLO

- Terraform 裝 kube-prometheus-stack；ServiceMonitor 抓 `/metrics`
- **SLO**：`/work` 可用性 99.5%、p95 < 500ms
- **告警**：多視窗燃燒率（1h + 5m，burn rate 14.4）→ Telegram
- **演練**：注入 20% 錯誤 → Firing → 修復後約 4 分鐘 Resolved
- 密碼與 token 放 gitignore 檔案（`git check-ignore` 驗證），範本見 `alertmanager.example.yaml`

---

## 踩雷紀錄

| Stage | 問題 | 原因 | 解法 |
|---|---|---|---|
| 1 | PowerShell 跑 Linux 指令失敗 | 不在 WSL | 先進 WSL（Ubuntu） |
| 1 | kind 下載到 404 | 網址版本號沒換 | 用 GitHub API 取最新版 |
| 1 | ruff `I001` | import 排序 | `ruff check --fix` |
| 2 | `docker run` 後 curl 被 reset | 容器啟動 ≠ 服務就緒 | K8s 用 readinessProbe |
| 2 | docker permission denied | 使用者不在 docker 群組 | 加入群組後重新登入 |
| 3 | GHCR 推送失敗 | image 名稱必須全小寫 | `${GITHUB_REPOSITORY,,}` |
| 3 | 本機 ruff 過、CI 失敗 | ruff 沒固定版本 | 固定版本 + 設 `known-first-party` |
| 3 | Node.js 20 淘汰警告 | action 版本舊 | `checkout@v5`、`setup-python@v6` |
| 4 | `apply` 被自動取消 | 多行一起貼，下一行被當成確認 | 要確認的指令單獨跑 |
| 5 | 告警疲勞 | WSL 時鐘飄移誤報、沒設頻率 | 停用誤報規則，設 `group_wait` / `repeat_interval` |
| 5 | Telegram `chat not found` | chat_id 錯（token 錯會是 401） | 先用 curl 打 API 驗證 |
| 5 | 沒錯誤時顯示 No data | 沒有 5xx 就沒有該序列 | 加 `or vector(0)` |
| 5 | p95 固定約 95ms | histogram 桶子太粗 | 精度取決於桶子邊界 |

**觀察**
- 錯誤預算是滾動窗口：演練滿 24 小時後滑出 `[1d]`，預算回到 100%
- Multi-window 效果：修復後 5m 窗口先歸零，告警不必等 1h 窗口降下來就解除
