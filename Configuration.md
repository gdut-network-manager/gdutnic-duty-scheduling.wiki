# 应用配置：数据库、登录和签到网络

本地部署修改 `data/.env` 后重启应用。Helm 部署把非敏感配置写入 values，密码引用 Kubernetes Secret。进程环境变量优先于 `data/.env`；已在后台保存的 SSO 设置优先于环境变量里的 SSO 默认值。

| 配置目标 | 设置方法 |
|---|---|
| 外部 MySQL | 创建数据库和专用用户，使其能在该库建表和更新数据。设置 `DB_BACKEND=mysql`、`MYSQL_HOST`、`MYSQL_PORT`、`MYSQL_DATABASE`、`MYSQL_USER`、`MYSQL_PASSWORD`。应用不用 root 账号连接。需要校验数据库证书时，`MYSQL_SSL_CA=certs/ca.pem` 指 `data/certs/ca.pem`。 |
| 公网 HTTPS | `PUBLIC_BASE_URL` 填浏览器实际使用的站点，如 `https://duty.example.com`；仅通过 HTTPS 访问时设置 `SESSION_HTTPS_ONLY=1`。本机纯 HTTP 测试不要开启 Secure Cookie。保持 `SESSION_SECRET` 稳定。 |
| Keycloak 登录 | 在身份提供方登记精确回调 `https://duty.example.com/api/auth/keycloak/callback`。管理端「其他设置 → SSO 设置」填写 realm 的 issuer、客户端标识、客户端类型、对应密钥和相同回调地址，启用后保存。用普通成员测试首次登录及本地账号绑定，再向其他人开放。 |

## 让签到识别成员的 IP

1. 在最外层 Nginx 的代理 `location` 内覆盖写 `proxy_set_header X-Real-Client-IP $remote_addr;`。先确认该层访问日志中的 `$remote_addr` 确实是测试设备的出口地址。
2. 设置 `CLIENT_IP_HEADER=X-Real-Client-IP`（Helm 字段是 `clientIpHeader`）。在真实入口发起一次请求，用应用访问日志中该连接的直连地址与 Ingress controller 的 Pod 或节点地址比对。`LOGIN_TRUSTED_PROXIES` 填**实际直连应用的可信代理**地址或专用 CIDR，多个用逗号分开。Service 的 ClusterIP 是目的地址，不能据此推断来源。限制直连 Ingress 的流量只来自外层代理，避免绕过覆盖写入的入口。
3. 重新部署，从成员设备经正式域名访问 `/api/network-access`，将 `ip` 与第一步日志比对。然后在「其他设置 → 打卡设置」分别设置签到、外勤的允许或排除网段。允许列表为空会禁止全部，建议分别在允许和不允许的网络上验收。

**两个列表用途不同：** `LOGIN_TRUSTED_PROXIES` 里是代理；打卡设置里是成员可签到的出口网段。若显示的仍是 Ingress 地址，先检查运行中容器里的这两个环境变量和代理地址是否匹配，再检查请求头是否到达应用。无需把整个集群网段加入信任列表。
