# 发布说明

## 下载地址

所有版本均发布在 GitHub Releases：

- 最新版本：<https://github.com/cuilan/disk-pulse/releases/latest>
- 全部版本：<https://github.com/cuilan/disk-pulse/releases>

## 当前版本

**v1.4.0**（2026-12-22）

主要更新：

- 标签任务支持编辑：可修改名称、打标模式、匹配规则、模板、颜色与自动运行状态
- 文件列表支持勾选多个文件后批量添加标签、批量移除标签、批量删除索引记录
- 标签支持重命名与合并
- 标签任务支持导入、导出与追加导入
- Web 管理端接入标签任务编辑、标签重命名/合并与文件批量操作
- 多机部署形态调整为 Agent 节点：`disk-pulse-agent` 无 Web 管理端，使用共享 PostgreSQL 数据库
- 单主机场景简化界面：隐藏冗余主机筛选，优化批量操作栏布局

完整变更见 [更新日志](../CHANGELOG.md)。

## 产物与命名规则

每个版本提供以下产品：

| 产品 | 说明 |
| --- | --- |
| `disk-pulse-kernel` | 单机内核版，内置 Web 管理端 |
| `disk-pulse-trial` | 15 天试用版，独立 SQLite 数据库与试用状态 |
| `disk-pulse-agent` | Agent 节点，无 Web 管理端，需要共享 PostgreSQL |

支持的系统与架构：

| 系统 | 架构 |
| --- | --- |
| Windows | `386`、`amd64`、`arm64`（`.exe`） |
| Linux | `386`、`amd64`、`arm64` |
| macOS（darwin） | `amd64`、`arm64` |

文件命名格式：

```text
disk-pulse-<产品>_<版本>_<系统>_<架构>[.exe]
disk-pulse-<产品>_<版本>_<系统>_<架构>[.exe].sha256
```

示例：

```text
disk-pulse-kernel_1.4.0_windows_amd64.exe
disk-pulse-kernel_1.4.0_windows_amd64.exe.sha256
disk-pulse-kernel_1.4.0_linux_amd64
disk-pulse-kernel_1.4.0_linux_amd64.sha256
disk-pulse-kernel_1.4.0_darwin_arm64
disk-pulse-kernel_1.4.0_darwin_arm64.sha256
```

## 校验文件

每个二进制文件都附带同名 `.sha256` 校验文件，内容为对应二进制的 SHA256 摘要。

Linux：

```bash
sha256sum -c disk-pulse-kernel_1.4.0_linux_amd64.sha256
```

macOS：

```bash
shasum -a 256 -c disk-pulse-kernel_1.4.0_darwin_arm64.sha256
```

Windows PowerShell：

```powershell
Get-FileHash .\disk-pulse-kernel_1.4.0_windows_amd64.exe -Algorithm SHA256
Get-Content .\disk-pulse-kernel_1.4.0_windows_amd64.exe.sha256
```

## 版本历史

| 版本 | 日期 | 说明 |
| --- | --- | --- |
| v1.4.0 | 2026-12-22 | 标签任务编辑、批量文件操作、标签重命名/合并、Agent 节点形态 |
| v1.3.0 | 2026-08-19 | 产品形态拆分，试用版独立状态与 SQLite 数据库 |
| v1.2.0 | 2026-08-19 | 树形检索、忽略规则、自动打标、发布 SHA256 校验 |
| v1.1.0 | 2026-08-13 | 启动参数覆盖监听地址与端口 |
| v1.0.0 | 2026-08-11 | 多标签搜索、标签关系配置、盘符智能补全 |
| v0.9.0 | 2026-08-11 | 自动扫描、树形浏览、首次初始化扫描 |
| v0.8.1 | 2026-08-05 | 修复监听地址绑定问题 |
| v0.8.0 | 2026-08-04 | 自动扫描与可移动磁盘忽略（已废弃，请升级至 v0.8.1+） |
| v0.7.0 | 2026-08-03 | 后缀名标签组、界面偏好、多语言、树形视图（已废弃，请升级至 v0.8.1+） |
| v0.6.0 | 2026-07-30 | 标签颜色重构、文件详情美化、文件记录删除 |
| v0.5.1 | 2026-07-29 | 搜索优化、磁盘忽略 |
| v0.5.0 | 2026-07-28 | 配置调整与内核版拆分 |
| v0.4.0 | 2026-07-27 | 用户认证、PostgreSQL 支持、标签功能、单机模式 |

## 升级提示

- 升级前请备份配置目录与数据库
- 保留原配置目录和数据库文件，替换可执行文件即可
- 从 v0.7.0 / v0.8.0 升级的用户请直接使用 v0.8.1 及以上版本
- 更多升级与部署细节见 [部署指南](deployment.md)
