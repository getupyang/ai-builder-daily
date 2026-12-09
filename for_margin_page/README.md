# 研究讨论稿

这里收录可以公开阅读和批注的研究草稿。文章可能继续修订，引用时请注明日期。

[打开网页阅读目录](https://getupyang.github.io/ai-builder-daily/for_margin_page/)

- 2026-12-09　[长对话该不该换？让下一件事决定交接内容](https://getupyang.github.io/ai-builder-daily/for_margin_page/session-handoff-2026-12-09.html) · [Markdown 源稿](session-handoff-2026-12-09.md)

## 在另一台电脑继续阅读

选定一个正文网址后，请在各台设备使用相同地址。GitHub 文件、不同分支、Pages 网页和本地预览各有自己的网址。最好在开始批注前选定长期使用的版本。

仓库只提供文章。跨设备接续已有批注还需要在 Margin 中同步或迁移个人数据。请勿向公开仓库提交批注备份、聊天日志或凭据。

## 2026-12-09 · 目录与阅读页

记录及验证日期为 2026-12-09。分支为 `docs/margin-pages`。[3d2d3b1](https://github.com/getupyang/ai-builder-daily/commit/3d2d3b1efc4e253f18802db8a525bc919ee39b90) 新增公开稿和独立阅读目录。[8400145](https://github.com/getupyang/ai-builder-daily/commit/8400145) 让普通章节跳转保留正文网址，关闭 JavaScript 时仍可用原生锚点。

- 可编辑稿在本目录。对应的 [HTML 阅读目录](../docs/for_margin_page/index.html) 与[文章](../docs/for_margin_page/session-handoff-2026-12-09.html)放在 Pages 的发布目录，与日报分开。GitHub 文件视图可直接阅读 Markdown。批注请使用上方的固定网页链接。
- 按记录日的配置，Pages 使用 `main` 的 `/docs`。发布后站内目录路径为 `/ai-builder-daily/for_margin_page/`。后续修订尽量沿用文件名并保留原文锚点。站点配置、扩展的地址匹配和备份能力都可能变化。
- 已用 `git diff --check` 检查变更，用 Python 比对 Markdown 与 HTML 的正文和 78 处外链，用 Playwright 驱动本机 Chrome 离线检查 390 和 1280 像素宽度、目录进入文章、八节跳转、返回开头和禁用脚本后的链接。未做双机批注同步测试。
- 手动验收时可在本地打开 HTML 目录进入文章，点击第八节，预期滚动到相应标题且启用脚本时地址不变。也可用 `git diff --check 428da76..HEAD -- for_margin_page docs/for_margin_page` 核对本次目录变更。

## 2026-12-10 · GitHub Pages 发布

记录时间为 2026-12-10。将 `docs/margin-pages` 的阅读稿 [5eb80ad](https://github.com/getupyang/ai-builder-daily/commit/5eb80adf17d6aefcc8a6f002bc4a650bdcbaa739) 纳入 `main`，本目录 README 增加直接阅读链接。发布后可用 `gh api repos/getupyang/ai-builder-daily/pages/builds/latest` 核对构建版本，再打开上方链接，检查八节正文和目录跳转。Pages 配置或文章路径变更后需重新核对。
