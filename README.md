# NeoVeldrid — WorldTerminal 定制分支

> **注意：本仓库不是 NeoVeldrid 的官方仓库，也不是面向公众的发行版本。**
>
> 如果你在寻找 **NeoVeldrid** 图形库的官方源码、文档、NuGet 包或发布版本，请前往上游仓库：
> **[NeoVeldrid](https://github.com/jhm-ciberman/neo-veldrid)**

本仓库是 WorldTerminal 游戏引擎项目内部使用的个人 fork，仅以 git 子模块形式集成，用于引擎的构建与调试。本分支不发布 NuGet 包，不保证与上游同步，也不保证可独立使用。

## 差异

- 仅保留 **Vulkan** 后端：构建时通过控制 `Directory.Build.props` 中的 `ExcludeD3D11`、`ExcludeOpenGL` 排除 DirectX 与 OpenGL 后端，以减小最终构建包体。
- 移除上述后端对应的原生绑定依赖（Silk.NET.Direct3D11 / DXGI / OpenGL 等）。
- 更新节奏跟随 WorldTerminal 引擎的需求，可能与上游存在差异。

## 获取真正的 NeoVeldrid

- 上游仓库：[NeoVeldrid](https://github.com/jhm-ciberman/neo-veldrid)
- 官方文档：[NeoVeldrid 文档](https://jhm-ciberman.github.io/neo-veldrid/)
- NuGet 包：
  [![NeoVeldrid](https://img.shields.io/nuget/v/NeoVeldrid?label=NeoVeldrid)](https://www.nuget.org/packages/NeoVeldrid)
  [![NeoVeldrid.StartupUtilities](https://img.shields.io/nuget/v/NeoVeldrid.StartupUtilities?label=NeoVeldrid.StartupUtilities)](https://www.nuget.org/packages/NeoVeldrid.StartupUtilities)
  [![NeoVeldrid.SPIRV](https://img.shields.io/nuget/v/NeoVeldrid.SPIRV?label=NeoVeldrid.SPIRV)](https://www.nuget.org/packages/NeoVeldrid.SPIRV)

反馈问题请前往官方仓库，也请为其点上 Star，感谢支持。
