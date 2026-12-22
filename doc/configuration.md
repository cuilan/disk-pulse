# 配置说明

disk-pulse 的配置分为两部分：

1. **启动配置 `app.yaml`**：应用模式、日志、数据库连接，位于配置目录中
2. **运行时配置**：界面偏好、WebUI 监听地址与认证、扫描参数、自动扫描规则、标签颜色、标签类型组等，保存在数据库中，通过 Web 管理端的「设置」页修改

## 配置文件位置

默认配置目录：

| 系统 | 路径 |
| --- | --- |
| Windows | `%USERPROFILE%\.config\disk-pulse` |
| Linux / macOS | `~/.config/disk-pulse` |

首次启动时会在该目录自动生成最小可用的 `app.yaml` 和数据库文件：

- `disk-pulse-kernel`：`disk-pulse.db`
- `disk-pulse-trial`：`disk-pulse-trial.db`
- `disk-pulse-agent`：`disk-pulse-agent.db`（但 Agent 实际使用 PostgreSQL，见下文）

可以通过启动参数 `--config-dir` 指定其他配置目录。

## app.yaml

最小可用配置示例：

```yaml
app:
  mode: standalone

log:
  console:
    enable_console: true
    level: info
    console_format: text

database:
  driver: sqlite
  dsn: "/home/user/.config/disk-pulse/disk-pulse.db"
```

### app

| 字段 | 说明 |
| --- | --- |
| `app.mode` | 运行模式。`disk-pulse-kernel` 与 `disk-pulse-trial` 仅支持 `standalone`；`disk-pulse-agent` 仅支持 `agent` |

### log

日志分为控制台输出和文件输出两部分：

```yaml
log:
  console:
    enable_console: true
    level: info
    console_format: text
  file:
    enable_file: false
    level: info
    path: logs
    filename: disk-pulse.log
    add_source: false
    file_format: json
    file_max_size: 100
    file_max_backups: 3
    file_max_age: 7
    file_compress: false
```

- `level`：`debug`、`info`、`warn`、`error`
- `console_format`：`text` 或 `json`
- 文件日志支持按大小、份数和天数轮转，并可选择压缩历史日志

### database

支持 SQLite 与 PostgreSQL：

```yaml
database:
  driver: sqlite
  dsn: "./data/disk-pulse.db"
```

PostgreSQL 示例：

```yaml
database:
  driver: pgsql
  dsn: postgres://pguser:12345678@127.0.0.1:5432/disk_pulse_db?sslmode=disable
  max_open_conns: 32
  max_idle_conns: 8
  conn_max_lifetime_minutes: 30
  conn_max_idle_time_minutes: 10
  application_name: disk-pulse
  statement_timeout_seconds: 0
  lock_timeout_seconds: 0
```

| 字段 | 说明 |
| --- | --- |
| `driver` | 数据库驱动，`sqlite` 或 `pgsql` |
| `dsn` | SQLite 为数据库文件路径；PostgreSQL 为连接 DSN |
| `max_open_conns` | 最大连接数 |
| `max_idle_conns` | 最大空闲连接数 |
| `conn_max_lifetime_minutes` | 连接最长存活时间（分钟） |
| `conn_max_idle_time_minutes` | 连接最长空闲时间（分钟） |
| `application_name` | PostgreSQL 应用名 |
| `statement_timeout_seconds` / `lock_timeout_seconds` | PostgreSQL 语句/锁超时（秒） |

> 试用版 `disk-pulse-trial` 强制使用 SQLite，并使用独立的 `disk-pulse-trial.db`。
>
> Agent 模式 `disk-pulse-agent` 强制要求 `database.driver: pgsql` 且必须填写 `database.dsn`，不支持 SQLite，也不能配置 `server` 段。

## 运行时配置（Web 设置页）

以下配置保存在数据库中，通过 Web 管理端「设置」页修改，点击「保存配置」后生效（部分配置需要按提示重启服务）：

| 配置组 | 内容 |
| --- | --- |
| 界面偏好 | 登录后默认展示页、界面语言（简体中文 / English） |
| WebUI 配置 | 监听地址（默认 `0.0.0.0:8080`）、是否启用认证 |
| 扫描配置 | 扫描批量、写入队列、进度上报条数与间隔、校准批量、MFT 缓冲大小、增量扫描、网络挂载盘、容器挂载盘、可移动磁盘排除策略、跳过名称 |
| 自动扫描 | 自动扫描开关、扫描间隔、自动打标签、自动扫描规则 |
| 标签颜色 | 调色盘颜色分组 |
| 标签类型组 | 后缀名与文件类型的映射关系 |

> 修改监听地址或认证开关后，需要重启服务使新的监听/认证配置生效。Agent 模式没有 Web 管理端，因此没有 WebUI 相关配置。

## 命令行参数

```text
Usage: disk-pulse-kernel [options]

  -bind string
        临时覆盖 Web 管理端监听地址，例如 127.0.0.1 或 0.0.0.0
  -config-dir string
        配置目录，默认为 ~/.config/disk-pulse
  -p int
        临时覆盖 Web 管理端监听端口
  -port int
        临时覆盖 Web 管理端监听端口
  -version
        输出版本信息
```

说明：

- `--bind`、`--port` / `-p` 只对当前进程生效，不会写入数据库
- 长期配置请通过 Web 设置页修改并保存
- Agent 模式没有 Web 管理端，`--bind`、`--port` 对其没有实际作用

## 配置优先级

1. 命令行参数（`--bind`、`--port`）仅覆盖当前进程的监听设置
2. 数据库中的运行时配置（WebUI 监听地址、认证、扫描参数等）
3. `app.yaml`（应用模式、日志、数据库连接）
4. 程序内置默认值

## 备份建议

需要备份的内容：

- 配置目录下的 `app.yaml`
- SQLite 数据库文件（`disk-pulse.db` / `disk-pulse-trial.db`）
- 试用版的状态文件（位于配置目录中，用于记录试用状态）
- 使用 PostgreSQL 时备份对应数据库

SQLite 数据库建议在停止服务后复制，或使用 SQLite 在线备份方式；详细部署与备份说明见 [部署指南](deployment.md)。
