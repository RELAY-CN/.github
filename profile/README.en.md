<h1 align="center">
  <img src="../docs/images/relay-cn.svg" width="56" height="56" alt="RELAY-CN logo"><br>
  RELAY-CN
</h1>

<p align="center">
  <a href="README.md">简体中文</a> · <strong>English</strong>
</p>

Founded in 2021, RELAY-CN is a software development team specializing in multiplayer services for Rusted Warfare.

The team operates RELAY nodes and game servers, maintains public room listings and curates a library of community maps. It also develops tools for server administrators, map creators and client developers.

[Official website](https://www.rw.der.kim/) · [Service console](https://dash.rw.der.kim/) · [Connection guide (Chinese)](https://www.yuque.com/derdct/relay-cn/join) · [Map library](https://maps.rw.nebulapause.com/) · [Online map editor](https://relay-cn.github.io/TMX-Web-Edit/)

## Featured projects

| Project | Overview |
| --- | --- |
| [IronCore](https://github.com/RELAY-CN/IronCore) | Rusted Warfare server software with automatic match starts, ranked play and RELAY support. Available in Java and native builds. |
| [BetterGameList](https://github.com/RELAY-CN/BetterGameList) | Filters ads from public room listings while retaining support for the original game’s room list API. |
| [TMX Web Edit](https://github.com/RELAY-CN/TMX-Web-Edit) | A web editor for terrain, units and mission triggers. It exports TMX maps ready for use in Rusted Warfare. |
| [Rusted Warfare · libGDX](https://github.com/RELAY-CN/RustedWarfare-For-libGDX) | Desktop and Android ports share the game logic and maps from version 1.15, with mouse controls on desktop and touch controls on Android. |

<details>
<summary>Client screenshots · Linux and Android</summary>

<p align="center">
  <img src="../docs/images/libgdx-bridges-over-lava.webp" width="52%" alt="A match on Bridges Over Lava in the Linux client, with the build menu on the right">
  <img src="../docs/images/android-interlocked.png" width="43%" alt="A match on Interlocked in an Android emulator, with the minimap at the top right">
  <br>
  <em>Linux desktop client (left) and Android emulator (right).</em>
</p>

</details>

## Technology stack

| Engineering area | Languages and tools |
| --- | --- |
| [Server scheduling](https://github.com/RELAY-CN/DockerManager) · [Node management](https://github.com/RELAY-CN/DockerManager-Agent) | Go, Docker |
| [Task scheduling](https://github.com/RELAY-CN/TimeTaskQuartz) | Kotlin, Quartz |
| [Team website](https://github.com/RELAY-CN/RELAY-CN-Main-Web) · [Map editing](https://github.com/RELAY-CN/TMX-Web-Edit) | JavaScript, TypeScript, Vue 3, Canvas |
| [Client framework](https://github.com/RELAY-CN/RustedWarfare-Framework-Api) · [UI rendering](https://github.com/RELAY-CN/RustedWarfare-For-libGDX/tree/main/RmlUi) | Kotlin, C++17, libGDX, RmlUi, JNI |
| [Bytecode mapping](https://github.com/RELAY-CN/Devil) · [Bytecode rewriting](https://github.com/RELAY-CN/ASM-Framework) | Kotlin, Java, ASM |
| [Game simulation](https://github.com/RELAY-CN/RustedWarfare-Base-Engine) | C17 simulation core with examples in Rust, Java and Python |
| [Game AI agents](https://github.com/RELAY-CN/RustedWarfare-For-AI-Agent) · [Combat AI research](https://github.com/RELAY-CN/RustedWarfare-AI-Combat-Model) | Python, NumPy, MCP |

[All public repositories](https://github.com/orgs/RELAY-CN/repositories?type=public)

## Contact and partnerships

- **Project partnerships** · [Dr](https://github.com/deng-rui), team lead · [dr@der.kim](mailto:dr@der.kim)
- **Community** · QQ group 574579249
- **Technical feedback** · Issues in the relevant project repository

RELAY-CN is the upstream development team for [QuickLinkX](https://github.com/QuickLinkX).

---

Each project’s license governs its use and distribution. The [RELAY-CN team license](../LICENSE.md) applies unless a project specifies otherwise.
