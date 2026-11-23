# 本地安装：启动服务并完成第一次登录

准备 Git、Python 3.10 或更高版本（推荐 3.12，需包含 `venv`），以及带 Compose 插件且已启动的 Docker。下面由 Compose 运行 MySQL 8.4，应用运行在本机 Python 环境。

```bash
git clone https://github.com/gdut-network-manager/gdutnic-duty-scheduling.git
cd gdutnic-duty-scheduling
```

Linux / macOS 在项目根目录依次执行：

```bash
python3 -m server.init_data
docker compose --env-file data/.env up -d --wait mysql
bash start.sh
```

Windows 在 CMD 中把第一行换成 `python -m server.init_data`，同样启动 MySQL，最后执行 `start.bat`。初始化会创建 `data/.env` 和随机数据库密码；启动脚本负责虚拟环境和依赖。如果用已有 MySQL，初始化后先按[应用配置](Configuration)修改连接，再直接运行启动脚本。

1. 首次启动请保留控制台。从另一终端访问 `curl http://127.0.0.1:50025/readyz`，成功表示应用能查询数据库。
2. 用浏览器打开启动日志中的**完整随机管理地址**，设置原始管理员名称和密码。不要把此链接发给成员。
3. 成员入口是 `http://127.0.0.1:50025/`。先按[管理员指南](Administration)建好账号与班次，再用普通账号登录验证。

如果数据库未就绪，先运行 `docker compose --env-file data/.env ps mysql`，核对 `data/.env` 的主机和端口。本机 Compose 默认从 `127.0.0.1:3307` 访问，不是容器内的 `3306`。再次启动时保留 `data/`；先启动数据库，再运行同一启动脚本。
