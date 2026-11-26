# 自动部署说明

这个 fork 存在的唯一目的：跑 `.github/workflows/sync-upstream.yml`，
每天自动跟随上游 sub-store-org/Sub-Store 更新，部署到 Cloudflare Workers + Pages。

## 与 Yu9191 原版的不同

- `src/restful/token.js`：手工补过 `consumeShareTokenForRequest`
  （上游 2.44.30 新增的导出，适配层旧版没有，不补构建会失败）。
  今后上游再改 token 相关接口、构建失败时，先看这里。
- 其余文件与 Yu9191/sub-store-workers:main 一致。

## 密钥（仓库 Settings → Secrets and variables → Actions）

- `KV_NAMESPACE_ID`：Cloudflare KV 命名空间 SUB_STORE_DATA 的 ID
- `CLOUDFLARE_API_TOKEN`：Cloudflare API Token（需 Workers Scripts、KV、Pages 权限）
- `CLOUDFLARE_ACCOUNT_ID`：Cloudflare 账号 ID
- `PAGES_PROJECT_NAME`：Pages 项目名
- `WORKERS_SUBDOMAIN`：Workers 子域名前缀
- `BARK_KEY`（可选）：成功/失败通知

## 运行

- 每天 00:00（北京时间）自动检查上游，有更新才部署；无更新跳过。
- 手动跑：Actions → Sync Upstream Sub-Store → Run workflow，
  勾选 force 可强制部署。
- 部署成功后到 Sub-Store 前端确认版本号，再去 Surge 拉一次订阅验证。
