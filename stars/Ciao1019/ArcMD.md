---
project: ArcMD
stars: 2183
description: |-
    Proof that native MyGo apps can be works of art. ArcMD is an open-source Markdown editor delivering 120Hz fluid responsiveness—bringing Arc-inspired elegance and seamless performance to local writing.
url: https://github.com/Ciao1019/ArcMD
---

<div align="center">

<img src="docs/images/readme/intro-zh-CN.svg" width="840" alt="ArcMD — Arc 风格的本地 Markdown 编辑器">

简体中文 · [English](README.en.md) · [官网](https://arcmd.wl.do/) · [CLI 文档](https://arcmd.wl.do/cli/) · [路线图](https://github.com/Ciao1019/ArcMD/issues/80)

<a href="mygo.json"><img src="https://img.shields.io/badge/version-0.9.5-F21158" alt="版本 0.9.5"></a>
<img src="https://img.shields.io/badge/platform-macOS%20%7C%20Windows%20%7C%20Linux%20%7C%20Android-F25F11" alt="支持 macOS、Windows、Linux 与 Android">
<a href="https://github.com/egoist/mygo"><img src="https://img.shields.io/badge/built%20with-Go%20%2B%20MyGo-00ADD8?logo=go&amp;logoColor=white" alt="使用 Go 与 MyGo 原生开发"></a>
<a href=".github/workflows/build.yml"><img src="https://img.shields.io/badge/CI-GitHub%20Actions-2088ff?logo=githubactions&amp;logoColor=white" alt="CI 工作流配置"></a>
<a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-C912D6" alt="MIT 许可证"></a>

[![Listed on Awesome MyGo](https://awesomemygo.dev/badge.svg)](https://awesomemygo.dev/apps/arcmd)

<a href="https://trendshift.io/repositories/347199?utm_source=trendshift-badge&amp;utm_medium=badge&amp;utm_campaign=badge-trendshift-347199" target="_blank" rel="noopener noreferrer"><img src="https://trendshift.io/api/badge/trendshift/repositories/347199/daily?language=Go" alt="Ciao1019/ArcMD | Trendshift" width="250" height="55"/></a>
<a href="https://hellogithub.com/repository/Ciao1019/ArcMD" target="_blank"><img src="https://api.hellogithub.com/v1/widgets/recommend.svg?rid=882a0f4bf23e4cfe90cf8cf3395beaf6&claim_uid=OTFpImdJ2BM4aef" alt="Featured｜HelloGitHub" width="250" height="54" /></a>

<br>

<a href="https://github.com/Ciao1019/ArcMD/releases"><img src="docs/images/download-macos-zh-CN.svg" height="56" alt="下载 ArcMD macOS 版"></a>
<a href="https://github.com/Ciao1019/ArcMD/releases"><img src="docs/images/download-windows-zh-CN.svg" height="56" alt="下载 ArcMD Windows 版"></a>
<a href="https://github.com/Ciao1019/ArcMD/releases"><img src="docs/images/download-linux-zh-CN.svg" height="56" alt="下载 ArcMD Linux 版"></a>

<sub>当前版本 0.9.5 · <a href="https://github.com/Ciao1019/ArcMD/releases">全部安装包</a> · <a href="docs/building.md">从源码构建</a> · <a href="docs/plugins.md">插件规范</a> · <a href="docs/architecture.md">架构文档</a></sub>

</div>

<br>

https://github.com/user-attachments/assets/3054c150-eaed-4c51-ad8c-69cd7e30afee

<table>
  <tr>
    <td width="76" align="center" valign="middle">
      <a href="https://kestray.wl.do"><img src="https://kestray.wl.do/media/kestray-64.png" width="52" height="52" alt="Kestray" /></a>
    </td>
    <td>
      <strong>✨ 如果觉得产品不错，也可以支持下我的其他产品：<a href="https://kestray.wl.do">Kestray</a></strong><br>
      按下快捷键，马上搜到电脑里的任何线索——文件、按意思找的内容、录音里说过的话，还有视频里的那一句字幕。<strong>一句话、一段录音、一帧字幕，毫秒直达。</strong><br><br>
      <a href="https://kestray.wl.do"><img src="https://img.shields.io/badge/%E7%AB%8B%E5%8D%B3%E4%BD%93%E9%AA%8C_Kestray-kestray.wl.do-F25F11" alt="立即体验 Kestray" /></a>
    </td>
  </tr>
</table>

## Homebrew

桌面版需要 macOS 13 或更高版本。安装已公证的原生应用时会同时链接 `arcmd` 命令行工具。

```sh
brew install --cask ciao1019/tap/arcmd
```

独立命令行工具支持 macOS 13 及以上版本和 Linux。已安装桌面版的用户无需重复安装。

```sh
brew install ciao1019/tap/arcmd-cli
```

## 图片查看与批注

打开正文图片或知识卡片封面，可以缩放、拖动和切换图片。用「批注」添加手绘线条、箭头、矩形、椭圆或文字。选择「保存副本」会保留原图和现有引用。

裁剪、旋转或批注共享的本地 PNG、JPEG 时，如果选择覆盖，先查看引用列表。选择「仅覆盖当前引用」会生成新文件，只更新选中的位置。选择「覆盖全部引用」会替换原文件，原图备份在「最近删除」。

覆盖前会重新检查引用。如果确认期间引用列表变了，请核对新列表。无法读取原图时，批注会保留，可以重试或另存预览副本。裁剪保存失败也会保留选区。

在资料库或卡片选择器中快速编辑时，图片修改随卡片一起保存。取消编辑会丢弃暂存的修改，明确选择「保存副本」写出的文件会保留。卡片在其他地方被改动后，ArcMD 会停止写回，保留外部修改。

## 知识卡片

从「资料库 → 知识卡片」创建和整理卡片。卡片保存在空间的 `卡片/` 目录，每张都是独立的 Markdown 文件。

- 插入时选「引用嵌入」可跟随卡片更新，选「普通内容」可独立编辑。跨空间引用会在目标空间创建副本，并复制所需的本地图片。
- 在正文里把两张小卡片拖到一起即可并排。同行右侧只显示一个书签标记，侧边栏仍分别保留每张卡片的书签。拖动超高大卡片时，预览和占位都会暂时缩至中卡高度。
- 在正文或资料库里拖动封面调整裁切位置，或切换为完整显示。封面设置随卡片保存，同一张卡片的引用会一起更新。
- 删除卡片时，可选择同时删除未共享的图片附件。确认时会再次检查引用，已被其他内容使用的图片会保留。

## 性能

在包含 **100 万字符、549 个章节、500 张表格与 9,912 个单元格**的混合文档中，连续执行 **100 次**操作，在三个独立新进程中测量 CPU 单帧耗时与内存分配（取中位数）：

| 场景 | 场景构建 P50 | 场景构建 P95 | 含事件处理 P50 | 单次分配量 |
| --- | ---: | ---: | ---: | ---: |
| ⌨️ 正文输入 | **0.107 ms** | **0.159 ms** | **0.114 ms** | **0.030 MB** |
| ⌫ 退格删除 | **0.060 ms** | **0.106 ms** | **0.067 ms** | **0.016 MB** |
| 🔍 打开查找框输入 | **0.102 ms** | **0.154 ms** | **0.107 ms** | **0.030 MB** |
| 🈳 输入法连续候选更新 | **0.117 ms** | **0.156 ms** | **0.120 ms** | **0.042 MB** |
| 🖱️ 滚动（4,000 DIP） | **0.340 ms** | **2.143 ms** | **0.341 ms** | **0.331 MB** |

> 120 Hz 显示器的单帧预算约为 **8.3 ms**；「单次分配量」为每次操作的临时分配吞吐，非常驻内存。

<details>
<summary>测试环境与测量说明</summary>

- **硬件与环境**：Apple M5 / 24 GiB，macOS 26.5.1，Go 1.27.3，MyGo v1.0.0-beta.4，`CGO_ENABLED=0`。
- **统计口径**：通过无窗口宿主运行完整帧构建管线，测量 CPU 场景构建耗时；不包含系统事件分发、GPU 光栅化呈现与显示器延迟，因此不直接等同于端到端屏幕延迟。
- **复现方法**：详见[性能报告（英文）](docs/performance.md)与[基准测试工具（英文）](tools/perf/README.md)。

</details>

## 贡献者

[![Ciao1019/ArcMD on GitRanks: contributors](https://gitranks.com/badge/repo/Ciao1019/ArcMD/contributors-wall.svg?rows=5)](https://gitranks.com/repo/Ciao1019/ArcMD)

## 请我喝杯咖啡

<div align="center">

<img src="docs/images/readme/sponsor-wechat-zh-CN.png" width="680" alt="请我喝杯咖啡 — Cizai_ 的微信赞赏码" />

<br>

<sub>如果 ArcMD 对你有帮助，点一颗 ⭐ Star 同样是最好的支持。</sub>

<sub>💖 <a href="https://github.com/Ciao1019/ArcMD/issues/278">查看赞赏致谢墙</a></sub>

</div>

## Star History

<a href="https://www.star-history.com/?repos=ciao1019%2Farcmd&type=timeline&legend=top-left">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/chart?repos=ciao1019/arcmd&type=date&theme=dark&legend=top-left" />
   <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/chart?repos=ciao1019/arcmd&type=date&legend=top-left" />
   <img alt="Star History Chart" src="https://api.star-history.com/chart?repos=ciao1019/arcmd&type=date&legend=top-left" />
 </picture>
</a>

## 致谢与许可证

感谢 [LinuxDo](https://linux.do/) 社区的支持。参与贡献请查阅 [AGENTS.md](AGENTS.md)。

ArcMD 基于 [MIT License](LICENSE) 开源，第三方许可证声明保留于 [third_party](third_party/)。

