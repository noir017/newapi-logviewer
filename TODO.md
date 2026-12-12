# TODO

- [ ] [P1] 修复统计页热力图表头错位 — `heatmapCard` 首格空字符串改为占位 `<span></span>`（出处：`ui.html:1634`）
- [ ] [P2] 修复 `stats_test.js` 断言并将纯 Node 测试接入 CI — 适配 Chart.js `<canvas>`，并在 `.github/workflows/ci.yml` 加入 `channel_test.js`、`respout_test.js`（出处：`stats_test.js:111-175`、`.github/workflows/ci.yml`）
- [ ] [P2] 桌面头部改 flex 自适应，移除固定 `--hdr: 96px` — 解决 860–1400px 视口筛选行折行裁切问题（出处：`ui.html:12,37,59,99`）
- [ ] [P2] 新增 v2 归档命令行还原模式（如 `-cat`） — 流式展开 `$b`/`$n` 指针为完整 JSONL，便于离线排查（出处：`main.go:38-57`、`blob.go:53-56`）
- [ ] [P2] 升级 `Dockerfile.combined` 默认官方上游 `calciumion/new-api` 标签 — 当前仍停在 `v1.0.0-rc.33`，避免本地无参构建落到过旧基座镜像（出处：`Dockerfile.combined:12`）
- [ ] [P2]（待定）评估 `cached_tokens`/`reasoning_tokens` 入索引及 `cache_control` 漂移去重 — 涉及全量 reindex 成本，待拍板（出处：历史设计记录）
