# Razzia for TerraMaster TOS

Razzia  是面向 TerraMaster TOS 的应用说明与部署文档。

## 应用简介

Razzia 是面向小型活动的自托管开源问答平台，可在自有 NAS 上运行。

- 上游项目：https://github.com/Ralex91/Razzia
- Docker 镜像：ghcr.io/ralex91/razzia:4.1.1
- 项目仓库：https://github.com/waskevin/tnas-app-razzia

## 双架构支持

本项目按双架构准备，目标平台为：

- linux/amd64（x86_64）
- linux/arm64（aarch64）

镜像版本固定为 4.1.1，不使用 latest。官方 Compose 使用 3000 端口、`MANAGER_PASSWORD` 环境变量和 `/app/config` 持久化目录；发布前应分别在 amd64 与 arm64 节点完成镜像拉取和启动检查。

## Docker 运行示例

```bash
docker run -d --name razzia --restart unless-stopped -p 14561:3000 \
  -e TZ=Asia/Shanghai -e MANAGER_PASSWORD=change-me-before-production \
  -v ./config:/app/config ghcr.io/ralex91/razzia:4.1.1
```

应用提供 Web UI，TOS 宿主端口 14561 映射到容器 3000。`MANAGER_PASSWORD` 必须在部署时替换；题库和结果保存在 `/app/config`，用于升级和备份。

## 配置与数据

- 配置项以官方镜像文档为准。
- 不在仓库、镜像或 compose 文件中写入密码、令牌和私钥。
- 数据卷使用持久化目录，卸载时按用户选择保留或删除。

## 合规与维护

- 来源：上游项目和 Docker Hub 镜像。
- 版本：固定版本标签，变更时更新说明。
- 权限：默认不使用 privileged 和 host network。
- 许可证：以 Razzia 上游项目许可证为准。

## 相关链接

- 上游：https://github.com/Ralex91/Razzia
- 镜像：https://hub.docker.com/r/ralex91/razzia


## 仓库文件

- README.md：项目说明与双架构部署说明。
- app-metadata.json：镜像、版本和架构元数据。
- docker-compose.yml：基础容器启动示例。

## 仓库文件说明

`README.md` 为用户说明，`docker-compose.yml` 为部署配置，`app-metadata.json` 为应用元数据；其余文件按应用实际目录提供。
