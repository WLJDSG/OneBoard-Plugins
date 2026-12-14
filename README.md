# OneBoard-Plugins

OneBoard 官方插件市场仓库与第三方插件/主题开放开发套件（无需访问主程序源码即可开发兼容全套动态主题的插件与主题包）。

## 第三方插件与主题开发套件

| 目录 / 文件 | 用途 |
| --- | --- |
| [docs/插件与主题开发指南.md](docs/插件与主题开发指南.md) | `theme.json` / CSS 样式子集、JS 插件 `settingsPages` 表单及无源码原生插件主题适配契约 |
| [sdk/OneBoardPluginSDK.swift](sdk/OneBoardPluginSDK.swift) | 原生 `.bundle` 插件公开单文件 SDK（内置 `@objc` 宿主桥接与 `PluginThemeObserver` 动态主题跟随） |
| [sdk/OneBoardPluginSQLite.swift](sdk/OneBoardPluginSQLite.swift) | 原生插件轻量 SQLite 封装 |
| [templates/sample-js-plugin](templates/sample-js-plugin/README.md) | 带声明式设置页表单的 JS 插件最小可运行模板 |
| [templates/sample-theme](templates/sample-theme/README.md) | 可直接导入体验的 `theme.json` 主题包模板 |
| [CHANGELOG.md](CHANGELOG.md) | 官方插件市场更新日志 |
