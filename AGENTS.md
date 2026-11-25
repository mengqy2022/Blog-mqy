# 仓库协作公约（Codex / WorkBuddy / 人）

本文件是所有 Agent 在本仓库工作时的共同规则，保持工具中立。不要把任何单一工具专属的配置说明写进这里，也不要在仓库根目录新增 `CODEBUDDY.md` 等其他 Agent 记忆文件，否则会覆盖本文件的自动加载。

## 项目速览

- Astro 静态博客（Fuwari 模板），包管理器为 pnpm（见 `package.json`）。
- 文章在 `src/content/posts/`；新建文章用 `pnpm new-post <filename>`。
- 常用命令：`pnpm dev`（本地预览 `localhost:4321`）、`pnpm check`、`pnpm build`。
- 站点配置在 `src/config.ts` 与 `astro.config.mjs`。

## 写文章前必读

`src/content/AGENTS.md` 是文章级细则（frontmatter 字段顺序、标题层级、图片与代码块等）。创建或修改 `src/content/posts/` 下任何 Markdown 之前先读它；文章相关问题以该文件为准。

## 交接协议

本仓库可能由多个 Agent 先后接手（例如 Codex 和 WorkBuddy）。它们之间不共享会话上下文，只共享本仓库的文件和 Git 历史，因此：

1. 开工前先读 `HANDOFF.md`，确认上一次交接的提交、待办和文件占用情况。
2. 一个任务一个提交；提交信息采用 Conventional Commits 风格（`docs:` / `feat:` / `fix:` 等）。
3. 收尾时先更新 `HANDOFF.md`（当前提交、已完成、待办、已知问题、占用文件），再连同改动一起提交；不要把未提交的改动留给下一个接手者。
4. 同一文件不要被两个 Agent 同时修改。确有并行需要时，在 `HANDOFF.md` 的「占用中」栏写明 Agent、文件范围和用途，结束后清除。
5. 重要决策写进本文件、`HANDOFF.md` 或 Git commit message，不要只写在某个工具的私有记忆里。

## 修改后自检

- 文章改动：核对 frontmatter 与 `src/content/config.ts`，确认图片路径和外部链接；影响渲染时本地预览或跑 `pnpm build`。
- 配置或代码改动：至少跑 `pnpm check`；影响构建时跑 `pnpm build`。
- 确认 `HANDOFF.md` 与仓库实际状态一致。
