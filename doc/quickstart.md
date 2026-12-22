# 快速开始

本页介绍如何下载、启动 disk-pulse，并完成首次索引初始化。

## 系统要求

- **Windows**：Windows 10 / Windows 11 / Windows Server（amd64、arm64、386）
- **Linux**：主流发行版（amd64、arm64、386）
- **macOS**：Intel（amd64）与 Apple Silicon（arm64）
- **浏览器**：Chrome / Edge / Firefox 等现代浏览器
- **磁盘空间**：数据库文件会随索引文件数量增长，建议为配置目录预留足够空间

> Windows 下如果希望使用 MFT / USN 进行更高效的首次与增量扫描，建议以管理员身份运行程序；权限不足时日志中会出现 `usn watcher sync failed ... Access is denied.` 警告，部分增量能力可能受限。

## 下载

前往 [Releases](https://github.com/cuilan/disk-pulse/releases/latest) 下载对应平台的文件：

| 产品 | 适用场景 |
| --- | --- |
| `disk-pulse-kernel` | 单机使用，自带 Web 管理端 |
| `disk-pulse-trial` | 15 天试用版，使用独立试用状态和 SQLite 数据库 |
| `disk-pulse-agent` | 多机部署中的 Agent 节点，无 Web 管理端，需要共享 PostgreSQL |

文件命名示例：

```text
disk-pulse-kernel_1.4.0_windows_amd64.exe
disk-pulse-kernel_1.4.0_windows_amd64.exe.sha256
disk-pulse-kernel_1.4.0_linux_amd64
disk-pulse-kernel_1.4.0_linux_amd64.sha256
```

每个二进制文件都附带同名 `.sha256` 校验文件，建议下载后先校验完整性。

### 校验 SHA256

Linux：

```bash
sha256sum -c disk-pulse-kernel_1.4.0_linux_amd64.sha256
```

Windows PowerShell：

```powershell
Get-FileHash .\disk-pulse-kernel_1.4.0_windows_amd64.exe -Algorithm SHA256
Get-Content .\disk-pulse-kernel_1.4.0_windows_amd64.exe.sha256
```

两处哈希值一致即表示文件完整。

## 启动

### Windows

直接双击运行，或在 PowerShell 中执行：

```powershell
.\disk-pulse-kernel_1.4.0_windows_amd64.exe
```

### Linux / macOS

```bash
chmod +x disk-pulse-kernel_1.4.0_linux_amd64
./disk-pulse-kernel_1.4.0_linux_amd64
```

macOS 如果提示应用来自未验证的开发者，可以执行：

```bash
xattr -d com.apple.quarantine disk-pulse-kernel_1.4.0_darwin_arm64
```

### 默认行为

- 首次启动会自动创建配置目录 `~/.config/disk-pulse`（Windows 为 `%USERPROFILE%\.config\disk-pulse`）
- 配置目录下会生成最小配置文件 `app.yaml` 和数据库文件 `disk-pulse.db`
- 默认监听 `0.0.0.0:8080`，浏览器访问 `http://127.0.0.1:8080` 即可打开 Web 管理端
- 日志默认输出到控制台

### 常用启动参数

```bash
disk-pulse-kernel --help
disk-pulse-kernel --config-dir /path/to/config-dir
disk-pulse-kernel --bind 127.0.0.1 --port 8080
disk-pulse-kernel --version
```

| 参数 | 说明 |
| --- | --- |
| `--config-dir` | 指定配置目录，默认为 `~/.config/disk-pulse` |
| `--bind` | 临时覆盖 Web 管理端监听地址，例如 `127.0.0.1` 或 `0.0.0.0` |
| `--port` / `-p` | 临时覆盖 Web 管理端监听端口 |
| `--version` | 输出版本信息 |
| `--help` / `-h` | 输出帮助信息 |

> 命令行参数只对当前进程生效；长期配置请修改 `app.yaml` 或在 Web 设置页保存。

## 首次使用

1. 打开浏览器访问 `http://127.0.0.1:8080`。
2. 首次进入会显示初始化向导：选择需要建立索引的磁盘、是否忽略可移动磁盘等。
3. 完成初始化后，系统会自动创建扫描任务并开始建立索引；索引完成后即可在「搜索」页检索文件。
4. 也可以在「扫描」页手动创建整盘或子目录扫描任务，在「主机」页查看磁盘容量与启用/忽略状态。

### 关于登录认证

- 登录认证可以在首次初始化向导中选择开启，也可以在「设置 → WebUI 配置」中调整。
- 未启用认证时，界面右上角会显示「当前未启用安全认证，请注意访问控制风险」提示。
- 仅在本机使用（例如监听 `127.0.0.1`）时可以保持关闭。
- 如果服务需要被局域网或公网访问，请开启「启用认证」，按提示设置管理员密码（至少 8 位，默认管理员用户名为 `admin`），保存后重启服务生效。
- 开启认证后，建议通过 HTTPS 反向代理对外提供服务。

## 下一步

- [功能说明](features.md)：了解各页面能做什么
- [搜索语法](search.md)：学习关键词、标签、主机和磁盘的组合查询
- [配置说明](configuration.md)：修改端口、数据库、日志等配置
- [部署指南](deployment.md)：systemd 服务、反向代理与多机 Agent 部署
- [发布说明](releases.md)：产物说明与校验方式
