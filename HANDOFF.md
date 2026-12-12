# 交接单

所有接手者（Codex / WorkBuddy / 人）开工前读、收尾前写。只记仓库状态和事实，不写工具私有上下文。当前 HEAD 以 `git rev-parse --short HEAD` 为准。

## 当前状态

- 分支：`main`
- 工作区：以 `git status --short` 为准，交接时应为空
- 当前占用：无

## 已完成

- 2026-11-25：建立根目录 `AGENTS.md`（共享规则公约数）与本交接文件，明确 Git + 文本交接协议。
- 2026-12-12：新增 Bambu NFC 项目文章 `src/content/posts/bambu-nfc/index.md`（英文，`category: "Tools"`，`draft: false`），介绍用手机内置 NFC 把拓竹耗材 RFID 标签改造成可重复写入的 NDEF 标签，附已验证的设备与算法结论、限制与风险说明。

## 待办

- 私有落地页 `mqymmb.com/nfc/`（微信二维码）尚未上线：采用 Cloudflare Worker 方案，源码在仓库外，部署需 `wrangler login` 后执行 `wrangler deploy`。本仓库**不应**提交该落地页或二维码图片。
- 可选：若要为 Bambu NFC 文章补充实机截图，当前文章 `image: ""` 无封面。

## 已知问题 / 注意事项

- 根目录只保留 `AGENTS.md` 作为共享规则入口；不要新增 `CODEBUDDY.md`，否则部分 Agent 会优先加载后者。
- `src/content/AGENTS.md` 是文章细则，写文章前必须阅读。
- Skill / MCP 的「一份源、两处安装」在用户级配置中维护，两个配置文件只是薄注册层，不在本仓库内复制。
- `pnpm check` 当前有 14 个既有类型错误（`src/src/scripts/inventory-app.ts`、`src/components/Navbar.astro`、`src/pages/archive.astro`），与文章改动无关，本次未处理。
- 在受限沙箱中 `pnpm build` 会被批量删除守卫拦截（清理 `dist` 阶段），因此文章渲染只能依赖托管平台的构建结果验证。

## 占用中

| Agent | 文件范围 | 用途 | 起始时间 |
|:--|:--|:--|:--|
| 无 | — | — | — |

## 交接记录

| 日期 | Agent | 提交 | 摘要 |
|:--|:--|:--|:--|
| 2026-11-25 | WorkBuddy | 本次提交 | 建立共享规则与交接协议 |
| 2026-12-12 | WorkBuddy | 本次提交 | 新增 Bambu NFC 文章，记录私有落地页待办 |
