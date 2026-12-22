# disk-pulse

<p align="center">
  <img src="doc/octopus.png" alt="disk-pulse mascot" width="180" />
</p>

disk-pulse 是一款面向个人电脑、工作站和服务器的**磁盘扫描、文件索引与标签管理工具**。它为本地磁盘建立可检索的文件索引，并通过内置 Web 管理端提供搜索、标签、自动打标、扫描任务和主机磁盘资产查看能力。

它适合用来：

- 扫描磁盘并建立文件索引，持续跟踪新增、修改与删除
- 按名称、路径、主机、磁盘和标签快速搜索海量文件
- 通过标签规则自动整理归档文件、数据文件、备份文件和代码资料
- 在一个界面里查看主机、物理磁盘、逻辑卷、文件数量和容量概览
- 对多台机器做集中索引：主节点提供 Web 管理端，Agent 节点把本机扫描结果写入共享数据库

## 界面预览

| 概览 | 搜索 |
| --- | --- |
| ![概览](doc/images/overview.png) | ![搜索](doc/images/search.png) |

| 主机与磁盘 | 标签任务 |
| --- | --- |
| ![主机与磁盘](doc/images/hosts.png) | ![标签任务](doc/images/tag-tasks.png) |

更多界面截图见 [功能说明](doc/features.md)。

## 功能特性

- **快速检索**：支持关键词、路径、主机、磁盘和标签组合查询，提供列表与树形两种浏览方式
- **标签体系**：标签云、颜色管理、重命名/合并、批量加标签，以及按后缀名、关键字、正则表达式自动打标
- **磁盘扫描**：支持整盘扫描、子目录扫描、扫描任务历史与自动扫描规则；Windows 下结合 MFT / USN 提升首次与增量扫描效率
- **主机与磁盘资产**：查看主机信息、物理磁盘、逻辑卷/分区、容量使用率与启用/忽略状态
- **文件详情**：查看文件元信息、标签与内容预览，支持打开文件和定位到目录
- **灵活存储**：默认使用 SQLite，零配置开箱即用；也支持连接 PostgreSQL，供多节点共享索引
- **安全与界面**：可选开启登录认证，支持简体中文 / English 界面

## 产品形态

| 产物 | 说明 |
| --- | --- |
| `disk-pulse-kernel` | **单机内核版**，内置 Web 管理端，默认使用 SQLite，也可使用 PostgreSQL，适合个人或单机部署 |
| `disk-pulse-trial` | **15 天试用版**，使用独立的试用状态和 SQLite 数据库，适合体验完整功能 |
| `disk-pulse-agent` | **Agent 节点**，无 Web 管理端，将本机扫描结果写入主节点共享的 PostgreSQL 数据库，用于多机集中索引 |
| `disk-pulse-sdk` | 面向 Windows 原生客户端集成本地内核的 SDK，随桌面端分发，不在本仓库单独发布 |

## 快速开始

1. 前往 [Releases](https://github.com/cuilan/disk-pulse/releases/latest) 下载对应平台的文件。
2. 解压后运行 `disk-pulse-kernel`（Windows 为 `.exe`，Linux / macOS 需先赋予执行权限）。
3. 浏览器打开 `http://127.0.0.1:8080`。
4. 按首次初始化向导选择需要索引的磁盘，等待扫描完成即可开始搜索。

> 登录认证可在首次初始化向导或「设置 → WebUI 配置」中开启。未启用认证时，界面右上角会显示安全提示；如果服务监听在局域网或公网地址，建议开启认证。

更详细的步骤见 [快速开始](doc/quickstart.md)。

## 文档

- [快速开始](doc/quickstart.md)：下载、启动、首次初始化与认证设置
- [功能说明](doc/features.md)：各页面功能与界面截图
- [搜索语法](doc/search.md)：关键词、标签、主机、磁盘语法与高级选项
- [配置说明](doc/configuration.md)：`app.yaml` 配置、数据库与命令行参数
- [部署指南](doc/deployment.md)：Linux systemd、反向代理、Agent 多机部署与数据备份
- [发布说明](doc/releases.md)：版本产物、文件命名、校验方式与下载入口
- [更新日志](CHANGELOG.md)：完整版本变更记录

## 下载与发布

发布产物统一放在 [GitHub Releases](https://github.com/cuilan/disk-pulse/releases)，文件命名规则如下：

```text
disk-pulse-<产品>_<版本>_<系统>_<架构>[.exe]
disk-pulse-<产品>_<版本>_<系统>_<架构>[.exe].sha256
```

例如 `disk-pulse-kernel_1.4.0_windows_amd64.exe` 及其对应的 `.sha256` 校验文件。下载后建议先校验 SHA256，再运行程序。

## 反馈与支持

- 使用问题、功能建议和 Bug 反馈请前往 [Issues](https://github.com/cuilan/disk-pulse/issues)
- 提交问题时请尽量附上系统版本、程序版本、运行模式和复现步骤

## 仓库说明

`disk-pulse-kernel` 是私有源码仓库，不开放源代码。本仓库 `disk-pulse` 用于公开发布功能说明、使用文档、版本更新日志和二进制 Release，详细技术实现不在本仓库中展开。

这只小章鱼会在后续文档与发布页面中继续陪着这个项目。
