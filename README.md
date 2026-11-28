# Coral for TerraMaster TOS

用于 TerraMaster TOS 的容器应用说明与发布准备材料。

## 应用信息

- 上游项目：https://coralproject.net/
- Docker 镜像：`coralproject/talk:9.11.8`
- 架构：linux/amd64、linux/arm64（已通过 Docker Hub 多架构标签核验）

## 运行示例

```bash
docker compose up -d
```

编排包含 MongoDB 4.2 和 Redis 3.2 依赖，服务监听 5000 端口；部署前请把 `SIGNING_SECRET` 替换为随机值。仓库不包含真实凭证。

官方安装说明：https://docs.coralproject.net/

## 状态

- 本地说明材料已准备。
- TerraMaster 审核：未提交。
- 本仓库仅用于应用说明与打包准备。
