# 维护主页

这个目录可以直接作为公开仓库 `qued02/qued02` 的内容，根目录 README.md 会显示在个人主页。

- 修改介绍：编辑 README.md。现在的介绍根据已有公开项目撰写，没有添加学校、职位、奖项等未确认信息。
- 修改动画：编辑 header.svg 和 footer.svg。动画由 SVG 内 CSS 实现，不需要 JavaScript 或 GitHub Actions。
- 修改项目卡片：根目录中 light / dark 两种版本对应浅色与深色主题。
- 减少动态效果：SVG 遵循系统 prefers-reduced-motion 偏好，关闭动画后依然保留完整内容。
- 装饰徽章来自 shields.io；核心横幅和卡片都在本仓库，徽章服务不可用不影响正文。
- GitHub 不支持在个人 README 中运行自定义 JavaScript，无法直接嵌入独立博客的悬停组件或页面路由。

设计参考 LofiSu 主页的简洁信息组织；图形、配色与文案为本主页重新制作，没有复用对方个人经历或博客资源。
