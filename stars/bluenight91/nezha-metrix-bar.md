---
project: nezha-metrix-bar
stars: 2
description: |-
    Nezha Monitoring (哪吒监控 V2) dashboard for Metrix.Bar — servers, services & alerts in your menu bar
url: https://github.com/bluenight91/nezha-metrix-bar
---

# Nezha for Metrix.Bar

[![License: AGPL-3.0-only](https://img.shields.io/badge/License-AGPL--3.0--only-blue.svg)](LICENSE)
[![Metrix.Bar](https://img.shields.io/badge/for-Metrix.Bar-0A94F2.svg)](https://metrix.bar/)
[![Nezha](https://img.shields.io/badge/monitor-Nezha%20V2-0338D6.svg)](https://nezha.wiki/)

哪吒监控 V2（[Nezha Monitoring](https://nezha.wiki/)）的 [Metrix.Bar](https://metrix.bar/) 菜单栏与桌面小组件 —— 在 macOS / Windows / Linux 上随时查看多台服务器的在线状态、带宽与资源占用，服务探测可用性，以及需要关注的事项。

**English:** A read-only Metrix.Bar menu-bar and desktop-widget dashboard for Nezha Monitoring V2 — multi-server status, bandwidth, service probes, and an attention stream.

| Servers（深色 · 2 列网格 + 汇总） | Light（浅色主题） |
| --- | --- |
| ![Servers Dark](assets/servers-dark.png) | ![Servers Light](assets/servers-light.png) |

| 单机详情 · 概览（资源与网络曲线） | 单机详情 · 网络（多线路延迟对比） |
| --- | --- |
| ![Detail Overview](assets/detail.png) | ![Detail Network](assets/detail-network.png) |

| Services（服务探测 · 支持目标打码） | Traffic（双进度条对比 · 消耗速率预测） |
| --- | --- |
| ![Services](assets/services.png) | ![Traffic](assets/traffic.png) |

| Alerts（关注事项 + Plus Inbox 告警） | Servers（紧凑可排序表格视图） |
| --- | --- |
| ![Alerts](assets/alerts.png) | ![Servers Table](assets/servers-table.png) |

| Notch（Plus · 刘海屏展开卡片） | Desktop Widget（大尺寸全局总览） |
| --- | --- |
| ![Notch Expanded](assets/notch.png) | ![Desktop Widget](assets/widget.png) |

面板宽度支持 400px / 460px / 520px 三档统一调节，高度会随条目数自适应收缩，内容较多时可滚动。

## 功能

- **托盘** — 默认 `21/21 · 1.2M/s` 在线数 + 总带宽，共 7 种格式可配，含 3 种 macOS 富渲染模式（箭头严格垂直对齐的双行紧凑速率、速率 + 迷你面积图、CPU + 迷你趋势图），不支持平台自动回退文本；纯文本模式采用 `K/s` 起步单位 + 等宽数字空格固定宽度，并启用 `tray.monospacedTitle` 彻底消除宽度抖动；支持通过 `showTrayIcon` 自由开关菜单栏 Logo，或开启 `hideTrayWhenHealthy` 在全绿时自动隐藏菜单栏项、异常时立即浮现（Metrix.Bar 0.4.1+）；右键菜单支持原地稳定刷新、去重刷新项、级联子菜单切换分组 / 直达带徽章的各标签页、一键切换 URL/IP 打码与快捷打开哪吒；支持在设置中录制全局快捷键（`quickShortcut`）一键直达告警并刷新
- **刘海屏 Notch（Plus）** — 左右侧翼显示健康着色图标 + 紧凑数值（支持聚合网速 / 双行上下行速率 / 下行 / 上行 / 平均 CPU / 在线数共 6 种模式），悬停/点击展开采用深色语义主题的 OLED 三格 KPI 趋势磁贴与分组热点节点/告警卡片（刷新失败或过期时标注上次更新时间）；节点离线、探针异常、流量超限或收到 Inbox 告警时自动弹出限时动态岛，在 Metrix.Bar 0.3.3+ 中开启「Allow automatic notch expansion」后严重告警还可自动短时展开详情卡片
- **精致视觉、沉浸式窗口与键盘快捷键** — `material="solid"` 通透纯色基底 + `window-style="immersive"` 沉浸式窗口（Metrix.Bar 0.5.0+） + `match-media` 极细发丝边框 + 全宽等分顶部标签栏 + 自适应内容高度；支持 `panelWidth` 小（400px）/ 中（460px）/ 大（520px）三档统一面板宽度；独立窗口支持在所有桌面空间可见（`windowAllWorkspaces`，0.5.2+）与严重告警任务栏/Dock 闪烁提醒；Metrix.Bar 0.4.2+ 通过 `env.openMode` 在打开前首帧确定 Flyout / Dialog / Window / Fullscreen 布局，旧版自动沿用 viewport 回退；面板内支持 `Cmd/Ctrl+R` 立即刷新与 `Esc` 从单机详情返回列表，关键交互控件统一采用原生 `ButtonBase`，服务器卡片/表格行支持右键快捷菜单并在 macOS 提供触感反馈（0.5.3+）；独立策划的克制色板（常规数字保持主字色，状态/趋势采用哪吒蓝、天青、翡翠绿与靛蓝点缀）、顶部 4 格微渐变 KPI 趋势磁贴与无边框 SVG 图标按钮
- **服务器 Tab** — 哪吒原生分组 + 星标 Watchlist（`全部 / 已选` 切换，托盘与汇总跟随关注范围；空关注 = 全部）
  - 顶部 4 格趋势 KPI 磁贴：在线比、↓/↑ 实时带宽迷你图、平均 CPU 迷你图；下方轻排累计 ↓↑ 流量与异常提示；离线机器的旧速率不会计入实时汇总
  - 双视图切换：Flyout 默认 3 层精炼卡片网格，亦可一键切至**可排序紧凑表格**（支持按节点 / CPU / 内存 / 磁盘 / 下行 / 上行 / 负载点击升降序）；在宽窗口或独立 App（宽度 ≥ 860 DIP）自动展开**左侧列表 + 右侧实时详情**双栏布局
  - 超过 6 台时支持名称 / 备注搜索；自适应分组导航栏在 2–8 个分组时自动在全宽胶囊条与横向滚动条间切换，超过 8 个分组切换为完整下拉选择；支持一台机器属于多个分组
  - 点击单机 → 详情：顶部固定 **`概览 | 网络 | 在线`** 三分段与 **`1天 / 7天 / 30天`**（PAT 模式）周期切换
  - 详情「概览」：规格、当前状态、实时与累计流量、一键复制摘要、CPU·内存面积图、自适应 `B/s`–`GB/s` 单位的实时网络折线图（配单位胶囊与悬停读数，需 Dashboard 启用 TSDB）以及紧凑延迟速览入口
  - 详情「网络」：全量监控线路统一时间轴折线图 + 等宽对齐明细表（`线路 | 延迟 | 最低–最高 | 丢包`），支持**点击多条线路叠加对比**并自动缩放 Y 轴，顶部一键恢复全部线路
  - 详情「在线」：在线率 / 累计在线 / 累计离线 / 最后活跃 + 每日在线时长条（`/api/v1/server/{id}/online-history`）
- **桌面小组件** — small / medium / large 三种尺寸（按 `demand.widgetFamilies` 按需生成，60 秒节流缓存避免高频重绘图表）、完整中英本地化、四种可配置内容：全局总览（小尺寸居中大号在线比与对称网速、中尺寸精简 2×2 指标与累计流量、大尺寸含聚合带宽趋势图与 CPU Top 3）、单服务器、周期流量、关注事项；单机支持 ID、唯一完整名称或跟随面板选中项，large 复用详情历史曲线；刷新失败或数据过期时保留上次读数并标注「未更新 · 上次 HH:mm」；Metrix.Bar 0.4.3+ 自动呈现彩色官方标志，旧版本平滑回退单色图标
  - Metrix.Bar 0.3+ 支持安装多个 Nezha 实例以同时放置不同模式的小组件或监控多套哪吒集群
- **流量 Tab** — 周期流量提醒（来自 `/api/v1/service` 的 `cycle_transfer_stats`）：每条周期一张卡，显示已用/配额、剩余量、已用流量占比与周期时间占比双进度条对比、精简周期起止与剩余时间；按当前速率预计期末超额时高亮提示预计百分比，≥80% 变橙、≥95% 变红
- **服务 Tab** — HTTP / Ping / TCP 探测列表：存活率、最新延迟、失败标红；类型过滤；支持通过设置项 `maskServiceTargets` 或筛选栏右侧快捷按钮一键对探测目标 URL / 域名 / IP 脱敏打码
- **关注 Tab + Plus Inbox 告警** — 实时关注事项（离线主机 + 失败探测 + 周期流量阈值）+ **Metrix.Bar Plus 收件箱 Webhook / 邮件告警流**（接收哪吒后端完整规则告警，支持展开详情、一键复制对勾反馈、标记已读/未读与二次确认删除，0.5.4+ 呈现原生危险态删除按钮，未绑定时一键直达收件箱设置）+ PAT `nezha:alertrule:read` 告警规则列表
- **通知、无障碍与省流恢复** — 离线 / 探测失败 / 周期流量 / Inbox 告警均支持点击通知直达对应节点或告警；在 Metrix.Bar 0.3.3+ 支持副标题、macOS 通知分组、单次多条告警自动合并以及低优先级静音推送，在 0.5.3+ 按严重程度自动附带 `notification.level`（`timeSensitive` / `active` / `passive`）；在 0.3.4+ 启用 `keep-alive="true"` 后台持续推送；在 0.4.5+ 系统凭据库解锁恢复 PAT 时自动重置缓存与权限域；在 0.4.6+ 响应订阅变更同步 Inbox（减少未绑定时的后台空轮询）、支持 `prefers-reduced-motion` 减弱动态与 `prefers-contrast` 提高对比度，未配置或鉴权失败时支持一键打开看板设置页；同时基于 `$metrix.outputs()` 按需裁剪渲染与详情请求，并监听 `network.change` 在唤醒/切网后即时重连刷新
- **认证** — 游客模式（站点需允许未登录读取）或 PAT；强制登录站点会显示明确的「请填写 API Token」提示
- **数据通道** — `liveUpdates` 开启时，游客站点使用 `/api/v1/ws/server` WebSocket + 每 30 秒 REST 对账；关闭后完全使用 REST。PAT 始终按配置间隔（2–60s）进行 REST 轮询（Worker 的 WebSocket 无法携带 `Authorization` 头，把 PAT 放进 URL 会泄漏）
- **分级刷新** — 服务数据至少 15 秒、设置与分组 5 分钟、告警规则 60 秒更新一次，游客 WebSocket 健康期间后台定时任务自动退避至 ≥ 15 秒并跳过空刷新；桌面小组件按需构建且图表缓存节流 60 秒（上下线/告警/手动刷新即时更新）；手动刷新立即拉取全量。详情请求并行、去重，缓存最多保留 8 个服务器/周期条目
- **只读** — 不做终端、文件管理、MCP 等写操作

## 安装

### 方式 A：通过 registry（推荐）

[Awesome.Metrix.Bar](https://awesome.metrix.bar/) 已预设在 Metrix.Bar 默认目录源中（可在 **Settings → Registries** 确认启用），可直接打开以下一键直装链接从 Awesome registry 安装 **Nezha**（支持在看板菜单中一键检查更新）：

```text
metrixbar://install/nezha?registry=awesome
```

若手动添加目录源，可在 **Settings → Registries** 填入：

```text
https://awesome.metrix.bar/dashboards/index.json
```

### 方式 B：一键直装链接

在浏览器地址栏打开（或在终端运行 `open "..."`），Metrix.Bar 会拉取最新 `nezha.bar`、展示权限摘要，并保留更新来源以便在看板菜单中检查更新：

```text
metrixbar://install?url=https%3A%2F%2Fraw.githubusercontent.com%2Fbluenight91%2Fnezha-metrix-bar%2Fmain%2Fnezha.bar
```

### 方式 C：手动导入

1. 下载 [nezha.bar](nezha.bar)
2. 在 Metrix.Bar 中导入该文件并确认权限（仅申请你填写的 Dashboard 域名网络访问）

## 配置（Inputs）

| 输入 | 类型 | 说明 |
| --- | --- | --- |
| `baseURL` | string（必填） | Dashboard 地址，如 `https://nezha.example.com` |
| `apiToken` | secret（可选） | PAT（`nzp_…`）。推荐 scope：`nezha:inventory:read`、`nezha:server:read`、`nezha:service:read`，可选 `nezha:alertrule:read`。站点开启 `force_auth` 时必填 |
| `refreshInterval` | select | 轮询间隔：2s / 5s（默认）/ 10s / 30s / 60s |
| `liveUpdates` | bool | 游客模式使用 WebSocket + 30 秒 REST 对账（默认开）；关闭则完全 REST；PAT 始终 REST |
| `trayFormat` | select | 托盘显示：4 种文本格式 + 3 种 macOS 富渲染格式（`stacked_rate` / `rate_spark` / `cpu_spark`） |
| `showTrayIcon` | bool | 在菜单栏中显示或隐藏哪吒 Logo（默认开，同时适用于文本与 macOS 富渲染模式） |
| `hideTrayWhenHealthy` | bool | 全部节点在线、探针正常且无流量/未读告警时自动隐藏菜单栏项，出现异常时立即浮现（默认关，需 Metrix.Bar 0.4.1+，不影响侧边栏） |
| `notchMetric` | select | 刘海屏右侧翼紧凑指标：`rate` 聚合网速（默认）/ `stacked_rate` 双行上下行 / `down` 下行 / `up` 上行 / `cpu` 平均 CPU / `online` 在线数 |
| `notchActivity` | bool | 离线 / 探针异常 / 流量超限 / Inbox 告警时弹出刘海屏动态岛（默认开）；在 Metrix.Bar 0.3.3+ 看板显示设置中开启「Allow automatic notch expansion」后严重告警可自动短时展开 |
| `serverView` | select | 服务器布局：`auto` 自动（默认，弹窗卡片 / 宽窗表格）/ `cards` 卡片 / `table` 表格 |
| `panelWidth` | select | 菜单栏面板宽度：`small` 小（400px · 紧凑）/ `medium` 中（460px · 均衡，默认）/ `large` 大（520px · 宽松）；宽窗口与独立 App 自动展开 |
| `windowAllWorkspaces` | bool | 开启独立窗口或独立 App 时，在所有虚拟桌面 / Spaces 中保持可见（默认关，macOS / Linux X11，Metrix.Bar 0.5.2+） |
| `widgetMode` | select | 桌面小组件：`overview` 总览（默认）/ `server` 单机 / `traffic` 周期流量 / `attention` 关注 |
| `widgetServer` | string（可选） | 单机 Widget 留空时跟随面板选中的服务器；也可输入 ID 或不区分大小写的唯一完整名称，重名时须使用 ID |
| `offlineNotify` | bool | 服务器离线桌面通知（默认开） |
| `probeNotify` | bool | 探测失败桌面通知（默认开） |
| `trafficNotify` | bool | 周期流量跨越 80% / 95% 或按当前消耗速率预计提前耗尽时通知（默认开） |
| `maskServiceTargets` | bool | 在「服务」Tab 中对探测目标 URL、域名与 IP 地址脱敏打码（默认关，亦可在面板或右键菜单一键切换） |
| `quickShortcut` | shortcut（可选） | 全局快捷键（Metrix.Bar 0.4.1+ 原生录制）：存在告警时直达「关注」页，否则打开「服务器」页并立即刷新 |

PAT 在管理前端 **设置 → API Tokens** 创建；Token 只会保存在系统凭据库（secret input），不会出现在源码或日志中。

在系统小组件选择器中添加 **Metrix.Bar** 并选择 **Nezha**，即可放置桌面卡片（macOS 14+ 使用随包小组件扩展）。Metrix.Bar 0.3+ 支持安装多个 Nezha 实例以同时放置不同模式的小组件；系统控制刷新时机，仅 Widget 保持活跃时最快每分钟更新一次。看板标题、简介、配置说明（`<docs>`）以及全部设置标签、选项和帮助文本均已通过 `<locale lang="zh-Hans">` 与 `<locale lang="zh-Hant">` 适配 Metrix.Bar 简体中文、繁体中文与英文界面（0.3.3+ 自动切换，旧版平滑回退）。

### 桌面小组件异常排查

若 Metrix.Bar 更新后桌面卡片空白或系统扩展状态异常，在 Metrix.Bar 0.4.2+ 中，macOS、Windows 与 Linux 均可先打开 **设置 → 附属工具（Companion Tools）** 执行 **Check**；若提示未注册或需要设置，先执行 **Set Up**，再使用 **Refresh** 尝试恢复集成。Windows 也可使用一键 Widget 修复。仅在该流程后仍异常时再移除并重新添加卡片，无需优先重启应用或手动终止系统进程。

## 开发

```sh
git clone https://github.com/bluenight91/nezha-metrix-bar
node --test helpers.test.mjs runtime.test.mjs   # 纯函数 + 真实 .bar 脚本运行时测试（161 个）
```

- `nezha.bar` — 看板本体（单文件，协议 v0）
- `helpers.mjs` — 纯函数（数据合并 / 汇总 / 格式化），同步内联进 `nezha.bar`
- `helpers.test.mjs` — Node 内置 test runner 的纯函数单元测试
- `runtime.test.mjs` — 使用 mock fetch / WebSocket 执行真实 `.bar` 脚本，覆盖连接切换、WS 开关与健康调度退避、分级轮询、超时、详情并发去重、`openMode` 首帧布局与旧版回退、面板快捷键、`AlertDialog` 危险确认、`notification.level` 分级通知、独立窗口全空间与 `flashFrame`、右键 `contextMenu` 与 `shell.haptic`、`preflight` 隔离、面板高度、Widget 按需尺寸与 60 秒节流缓存及 Notch 陈旧提示等核心交互
- `assets/` — 截图（由 Metrix.Bar Local API `/v0/check` 的 fixture + screenshot 功能渲染，只使用虚构数据）

质量门：Metrix.Bar Local API `/v0/validate` + 带 fixture 的 `/v0/check`（Tab、星标、关注过滤、搜索、详情进出、告警跳转、四种 Widget 模式与三种尺寸）。

## 兼容性

- Nezha Monitoring **V2**（REST 路径为 `/api/v1` —— 路径版本与产品代际独立，勿改为 `/api/v2`）
- Metrix.Bar protocol v0，最低应用版本 `0.3.0+`；Notch 与 Inbox 告警需 Metrix.Bar Plus，macOS 桌面卡片需要 macOS 14+

## 更新日志

见 [CHANGELOG.md](CHANGELOG.md)。

## 许可

[AGPL-3.0-only](LICENSE)。图标来自 [LogoHub 的 Nezha 官方标志](https://logohub.afengblog.com/logo/nezha)（彩色版 + 暗色模板版）。

