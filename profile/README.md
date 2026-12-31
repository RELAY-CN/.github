<h1 align="center">
  <img src="../docs/images/relay-cn.svg" width="56" height="56" alt="RELAY-CN 标志"><br>
  RELAY-CN
</h1>

<p align="center">
  <strong>简体中文</strong> · <a href="README.en.md">English</a>
</p>

RELAY-CN 成立于 2021 年，是专注于《铁锈战争》（Rusted Warfare）联机服务与软件研发的技术团队。

团队运营 RELAY 中继节点和游戏服务器，维护公共房间列表与社区地图库，并为服务器管理员、地图作者和客户端开发者提供配套工具。

[官方网站](https://www.rw.der.kim/) · [服务控制台](https://dash.rw.der.kim/) · [联机接入文档](https://www.yuque.com/derdct/relay-cn/join) · [地图库](https://maps.rw.nebulapause.com/) · [在线地图编辑器](https://relay-cn.github.io/TMX-Web-Edit/)

## 代表项目

| 项目 | 功能与应用 |
| --- | --- |
| [IronCore](https://github.com/RELAY-CN/IronCore) | 《铁锈战争》服务端，支持自动开局、排位赛和 RELAY 中继，提供 Java 与原生版本。 |
| [BetterGameList](https://github.com/RELAY-CN/BetterGameList) | 识别并过滤公共房间列表中的广告，兼容原版游戏的房间列表接口。 |
| [TMX Web Edit](https://github.com/RELAY-CN/TMX-Web-Edit) | 网页版地图编辑器，支持地形绘制、单位放置和任务触发器配置，可导出游戏直接读取的 TMX 地图。 |
| [Rusted Warfare · libGDX](https://github.com/RELAY-CN/RustedWarfare-For-libGDX) | 桌面与 Android 客户端移植项目。两个平台共用原版 1.15 的游戏逻辑和地图，分别适配鼠标与触控操作。 |

<details>
<summary>客户端运行画面 · Linux 与 Android</summary>

<p align="center">
  <img src="../docs/images/libgdx-bridges-over-lava.webp" width="52%" alt="Linux 客户端在 Bridges Over Lava 地图上的对局，右侧为建造菜单">
  <img src="../docs/images/android-interlocked.png" width="43%" alt="Android 模拟器中 Interlocked 地图上的对局，右上角为小地图">
  <br>
  <em>左图为 Linux 桌面端，右图为 Android 模拟器。</em>
</p>

</details>

## 研发方向与技术栈

| 研发方向 | 主要语言与技术 |
| --- | --- |
| [服务器调度](https://github.com/RELAY-CN/DockerManager) · [节点管理](https://github.com/RELAY-CN/DockerManager-Agent) | Go、Docker |
| [定时任务](https://github.com/RELAY-CN/TimeTaskQuartz) | Kotlin、Quartz |
| [门户网站](https://github.com/RELAY-CN/RELAY-CN-Main-Web) · [地图编辑](https://github.com/RELAY-CN/TMX-Web-Edit) | JavaScript、TypeScript、Vue 3、Canvas |
| [客户端框架](https://github.com/RELAY-CN/RustedWarfare-Framework-Api) · [界面渲染](https://github.com/RELAY-CN/RustedWarfare-For-libGDX/tree/main/RmlUi) | Kotlin、C++17、libGDX、RmlUi、JNI |
| [字节码映射](https://github.com/RELAY-CN/Devil) · [字节码转换](https://github.com/RELAY-CN/ASM-Framework) | Kotlin、Java、ASM |
| [游戏数值模拟](https://github.com/RELAY-CN/RustedWarfare-Base-Engine) | C17 数值内核，提供 Rust、Java 和 Python 调用示例 |
| [游戏智能体](https://github.com/RELAY-CN/RustedWarfare-For-AI-Agent) · [战斗策略研究](https://github.com/RELAY-CN/RustedWarfare-AI-Combat-Model) | Python、NumPy、MCP |

[全部公开仓库](https://github.com/orgs/RELAY-CN/repositories?type=public)

## 联系与合作

- **项目合作** · 团队负责人 [Dr](https://github.com/deng-rui) · [dr@der.kim](mailto:dr@der.kim)
- **社区交流** · QQ 群 574579249
- **技术反馈** · 各项目仓库的 Issues 页面

RELAY-CN 是 [QuickLinkX](https://github.com/QuickLinkX) 的上游技术团队。

---

各项目的使用与分发条款以相应仓库的许可证为准。未另行声明的项目适用 [RELAY-CN 团队许可证](../LICENSE.md)。
