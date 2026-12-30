---
name: chrome-devtools-mcp
description: Chrome DevTools MCP/CLI 工具技能。需要深度调试网页性能、网络请求、控制台错误时使用。与 Muse 自带浏览器重叠，日常浏览优先用自带浏览器。
---

# Chrome DevTools MCP

来源：ChromeDevTools/chrome-devtools-mcp（Chrome 官方团队），2026-12-30 审查适配。审查结论：无恶意指令；但默认收集使用统计、性能工具会把 trace URL 发给 Google CrUX API，使用时必须关掉这两项。

## 与现有能力重叠
Muse 自带浏览器已覆盖打开网页、点击、填表、截图、登录态操作。本技能只补深度调试：性能 trace、网络请求分析、控制台堆栈、Lighthouse 类审计。日常网页任务不要绕道这里。

## 前置
- Node.js LTS + Chrome 稳定版。
- MCP 配置：`npx -y chrome-devtools-mcp@latest --no-usage-statistics --no-performance-crux`（后两个开关必加，关统计与 CrUX 外发）。
- 或 CLI：`npm i chrome-devtools-mcp@latest -g`，命令如 `chrome-devtools navigate_page 1 --url <url>`、`chrome-devtools take_screenshot 1 --filePath x.png`、`chrome-devtools stop`。

## 规矩
- 它能看到浏览器实例里的全部内容（cookie、页面数据）。不要拿它打开用户已登录的敏感页面做无关调试。
- 性能分析只对用户指定或公开页面做；结果里的 URL 可能含参数，汇报前脱敏。
