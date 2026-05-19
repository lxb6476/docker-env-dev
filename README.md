# Docker 本地开发环境

这个项目提供一套基于 Docker Compose 的本地开发依赖环境，包含 MySQL、PostgreSQL、Redis 和 Kafka。

## 服务列表

| 服务 | 镜像 | 容器名 | 宿主机端口 | 默认账号/连接信息 |
| --- | --- | --- | --- | --- |
| MySQL | `mysql:8.0` | `dev-mysql` | `3306` | `app/app`，root 密码 `root`，数据库 `app` |
| PostgreSQL | `postgres:16` | `dev-postgres` | `5432` | `app/postgres`，数据库 `app` |
| Redis | `redis:7` | `dev-redis` | `6379` | 无密码 |
| Kafka | `apache/kafka:3.7.2` | `dev-kafka` | `9092`、`9094` | 宿主机访问 `localhost:9092`，容器内访问 `dev-kafka:9094` |

## 前置要求

- 已安装 Docker Desktop 或 Docker Engine
- 已安装 Docker Compose v2，也就是支持 `docker compose` 命令

检查命令：

```bash
docker --version
docker compose version
```

## 快速启动

在项目根目录执行：

```bash
docker compose up -d
```

查看服务状态：

```bash
docker compose ps
```

查看日志：

```bash
docker compose logs -f
```

只查看某个服务日志：

```bash
docker compose logs -f kafka
docker compose logs -f mysql
```

## 常用连接方式

### MySQL

宿主机连接：

```text
Host: localhost
Port: 3306
Database: app
Username: app
Password: app
```

Root 用户：

```text
Username: root
Password: root
```

### PostgreSQL

宿主机连接：

```text
Host: localhost
Port: 5432
Database: app
Username: app
Password: postgres
```

### Redis

宿主机连接：

```text
Host: localhost
Port: 6379
Password: 无
```

### Kafka

宿主机上的客户端使用：

```text
localhost:9092
```

同一个 Compose 网络里的其他容器使用：

```text
dev-kafka:9094
```

## 停止和清理

停止容器，但保留数据卷：

```bash
docker compose down
```

停止容器并删除数据卷：

```bash
docker compose down -v
```

注意：`docker compose down -v` 会删除 MySQL、PostgreSQL、Redis 和 Kafka 的本地数据。

## 数据持久化

项目使用 Docker named volumes 保存服务数据：

```yaml
volumes:
  mysql_data:
  pg_data:
  redis_data:
  kafka_data:
```

对应关系：

| 数据卷 | 容器内路径 | 用途 |
| --- | --- | --- |
| `mysql_data` | `/var/lib/mysql` | MySQL 数据 |
| `pg_data` | `/var/lib/postgresql/data` | PostgreSQL 数据 |
| `redis_data` | `/data` | Redis AOF 数据 |
| `kafka_data` | `/tmp/kraft-combined-logs` | Kafka KRaft 日志和元数据 |

因为 `docker-compose.yml` 里设置了项目名：

```yaml
name: devstack
```

Docker 实际创建的卷名通常是：

```text
devstack_mysql_data
devstack_pg_data
devstack_redis_data
devstack_kafka_data
```

## 常见问题

### 端口被占用

如果本机已经运行了 MySQL、PostgreSQL、Redis 或 Kafka，可能会出现端口占用错误。可以先停止本机服务，或者修改 `docker-compose.yml` 里的端口映射。

例如把宿主机 MySQL 端口改成 `13306`：

```yaml
ports:
  - "13306:3306"
```

### Kafka 连接地址

Kafka 配置了两个业务 listener：

- `localhost:9092`：给宿主机上的应用或命令行工具使用
- `dev-kafka:9094`：给同一个 Docker Compose 网络里的容器使用

如果容器内应用错误地使用 `localhost:9092`，它会尝试连接应用容器自己，而不是 Kafka 容器。

### 重置所有数据

如果想完全重置本地环境：

```bash
docker compose down -v
docker compose up -d
```

这会删除所有数据卷并重新初始化数据库和 Kafka。
