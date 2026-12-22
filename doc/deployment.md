# 部署指南

本页介绍单机部署、systemd 服务、反向代理、多机 Agent 部署与数据备份。

## 单机部署（推荐）

`disk-pulse-kernel` 单机内核版自带 Web 管理端，适合个人电脑、工作站或单台服务器。

### Windows

1. 下载 `disk-pulse-kernel_<版本>_windows_<架构>.exe`
2. 建议以管理员身份运行，以便使用 MFT / USN 增量能力
3. 默认访问 `http://127.0.0.1:8080`
4. 配置和数据库默认位于 `%USERPROFILE%\.config\disk-pulse`

如果需要长期后台运行，可以使用 Windows 任务计划程序或 NSSM 将程序注册为服务。

### Linux systemd

仓库提供了 systemd 服务模板：

- [disk-pulse-kernel.service](../scripts/linux/disk-pulse-kernel.service)
- [disk-pulse-kernel.service.env](../scripts/linux/disk-pulse-kernel.service.env)

示例部署步骤：

```bash
sudo mkdir -p /opt/disk-pulse /var/lib/disk-pulse /etc/disk-pulse
sudo cp disk-pulse-kernel_1.4.0_linux_amd64 /opt/disk-pulse/disk-pulse-kernel
sudo chmod +x /opt/disk-pulse/disk-pulse-kernel
sudo cp scripts/linux/disk-pulse-kernel.service /etc/systemd/system/
sudo cp scripts/linux/disk-pulse-kernel.service.env /etc/disk-pulse/disk-pulse-kernel.env
sudo systemctl daemon-reload
sudo systemctl enable --now disk-pulse-kernel
sudo systemctl status disk-pulse-kernel
```

服务默认使用 `/var/lib/disk-pulse` 作为配置目录，数据库和 `app.yaml` 都会保存在该目录下。如需索引整盘文件，服务需要具备读取目标目录的权限（通常以 root 运行最省事，也可以改为专用用户并授予相应目录权限）。

查看日志：

```bash
sudo journalctl -u disk-pulse-kernel -f
```

### 手动后台运行

```bash
nohup ./disk-pulse-kernel --config-dir /var/lib/disk-pulse > disk-pulse.log 2>&1 &
```

## 监听地址与反向代理

- 默认监听 `0.0.0.0:8080`
- 仅本机使用时可以改为 `127.0.0.1:8080`，减少暴露面
- 修改监听地址后需要重启服务
- 临时覆盖：`./disk-pulse-kernel --bind 127.0.0.1 --port 8080`

### Nginx 示例

```nginx
server {
    listen 80;
    server_name disk-pulse.example.com;

    location / {
        proxy_pass http://127.0.0.1:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

建议在反向代理层配置 HTTPS，并在 Web 管理端「设置 → WebUI 配置」中开启登录认证。

## 多机集中索引（Agent 模式）

从 v1.4.0 开始，多机场景使用 `disk-pulse-kernel` 主节点 + 多个 `disk-pulse-agent` 节点：

- **主节点**：运行 `disk-pulse-kernel`，提供 Web 管理端，负责数据库初始化与集中查询
- **Agent 节点**：运行 `disk-pulse-agent`，没有 Web 管理端，启动后注册本机主机/磁盘并执行自动扫描与增量监听，将结果写入共享的 PostgreSQL 数据库
- 所有节点必须连接**同一个 PostgreSQL 数据库**

### 1. 准备 PostgreSQL

创建数据库，例如：

```sql
CREATE DATABASE disk_pulse_db;
```

### 2. 配置主节点

主节点 `app.yaml` 示例：

```yaml
app:
  mode: standalone

log:
  console:
    enable_console: true
    level: info
    console_format: text

database:
  driver: pgsql
  dsn: postgres://pguser:12345678@127.0.0.1:5432/disk_pulse_db?sslmode=disable
```

启动 `disk-pulse-kernel`，确认 Web 管理端可以正常访问。

### 3. 配置 Agent 节点

每台 Agent 节点使用相同的 PostgreSQL 数据库连接：

```yaml
app:
  mode: agent

log:
  console:
    enable_console: true
    level: info
    console_format: text

database:
  driver: pgsql
  dsn: postgres://pguser:12345678@127.0.0.1:5432/disk_pulse_db?sslmode=disable
```

注意：

- Agent 模式强制使用 `pgsql`，不能使用 SQLite
- Agent 配置中不能出现 `server` 段
- Agent 没有 Web 管理端，无法通过网页修改配置
- 建议先在主节点完成数据库初始化，再启动各 Agent 节点
- 各节点的主机标识默认使用系统主机名，确保不同节点主机名不冲突

启动 Agent：

```bash
./disk-pulse-agent --config-dir /var/lib/disk-pulse-agent
```

## 数据与备份

### SQLite（单机）

默认数据库位于配置目录：

- `~/.config/disk-pulse/disk-pulse.db`（Windows 为 `%USERPROFILE%\.config\disk-pulse\disk-pulse.db`）
- 试用版为 `disk-pulse-trial.db`

备份方式：

1. 停止服务
2. 复制配置目录下的 `app.yaml` 与数据库文件
3. 重新启动服务

### PostgreSQL

使用标准备份工具：

```bash
pg_dump "postgres://pguser:12345678@127.0.0.1:5432/disk_pulse_db?sslmode=disable" > disk_pulse_backup.sql
```

## 升级

1. 阅读 [更新日志](../CHANGELOG.md)，确认是否有配置或数据库变更
2. 停止当前服务并备份数据库与配置目录
3. 下载新版本二进制并校验 SHA256
4. 替换可执行文件，保留配置目录和数据库文件
5. 启动服务，访问 Web 管理端确认版本与数据正常

## 安全建议

- 对公网或局域网开放时务必开启登录认证，并使用 HTTPS
- 不要在公网直接暴露数据库端口
- 定期备份数据库与 `app.yaml`
- Agent 节点所在机器需要能访问主节点的 PostgreSQL，但不需要对外开放 Web 端口
