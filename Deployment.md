# Helm 生产部署

以下从项目根目录安装，主线是「外层 Nginx → ingress-nginx → 单副本应用 → 外部 MySQL」。准备可用的镜像标签、支持 RWO PVC 的存储类、Ingress controller、可连接的数据库，并由管理员预建命名空间 `nic-attendance`。

## 1. 准备 Secret 和 values

在目标命名空间预建名为 `duty-secret` 的 Secret，含 `MYSQL_PASSWORD`（与数据库一致）、`SESSION_SECRET`（长期保存的随机值）。启用 SSO 时按需提供 `KEYCLOAK_CLIENT_SECRET`。凭据使用你们的 Secret 管理方式分发。将下面保存为 `values-production.yaml`，替换示例地址和标签：

```yaml
image:
  repository: registry.example.org/apps/duty-scheduling
  tag: "replace-with-published-tag"
mysql:
  enabled: false
database:
  host: mysql.example.internal
  port: 3306
  name: gdutnic
  user: gdutnic
secrets:
  create: false
  name: duty-secret
publicBaseUrl: https://duty.example.com
sessionHttpsOnly: "1"
clientIpHeader: X-Real-Client-IP
environment:
  LOGIN_TRUSTED_PROXIES: "192.0.2.10/32"  # 示例，按应用实际直连来源替换
ingress:
  enabled: true
  className: nginx
  hosts:
    - host: duty.example.com
      paths:
        - path: /
          pathType: Prefix
  tls: []  # 本示例在外层终止 TLS，转发到 Ingress 的 HTTP 端口
```

需要由 chart 提供数据库时，可改用 `mysql.enabled: true`、`secrets.create: true`，由 chart 部署 MySQL StatefulSet 并生成配套密码。私有镜像仓库还需要在目标命名空间准备拉取凭据并设置 `imagePullSecrets`。

## 2. 接通入口并验收

外层 Nginx 参考源码 `docs/nginx-attendance.gdutnic.com.conf`：替换证书、域名和 upstream，保留 `Host`、覆盖写入 `X-Real-Client-IP`。内部走 HTTP 时避免 Ingress 再强制重定向到 HTTPS；如果内部走 HTTPS，则配置匹配的 TLS 主机名、SNI 与证书校验。

```bash
helm upgrade --install duty-scheduling ./helm -n nic-attendance \
  -f values-production.yaml --atomic --timeout 10m
kubectl -n nic-attendance rollout status deploy/duty-scheduling
kubectl -n nic-attendance get pvc,svc,ingress
curl -fsS https://duty.example.com/healthz
curl -fsS https://duty.example.com/readyz
curl -fsS https://duty.example.com/api/network-access
```

确认 PVC 为 `Bound`、`readyz` 成功、最后一个接口返回测试设备出口地址。原始管理员使用应用启动日志里的管理入口。应用固定单副本、`Recreate` 更新，升级会短暂停机。

## 其他入口与日常运维

- **外部 Nginx 直连：** `ingress.enabled: false`，设置 `service.type: NodePort` 和可用的 `service.nodePort`，upstream 指向节点与该端口；使用 `LoadBalancer` 时改指向分配的地址。限制只有代理可以访问该入口。
- **集群内 Nginx：** 关闭 Ingress，保留 `service.type: ClusterIP`，upstream 使用 `http://duty-scheduling.nic-attendance.svc.cluster.local:80`。重新核对直连代理地址。
- **GitLab CI：** 给部署 ServiceAccount 授予目标命名空间内管理 chart 资源及 Helm release Secret 的权限。将其 kubeconfig 和部署 values 分别以单行 base64 保存为受保护变量 `KUBECONFIG_DATA`、`VALUES_BASE64`，设置 `DEPLOY_NAMESPACE=nic-attendance`。配置仓库凭据 `HARBORHOST`、`USERNAME`、`PASSWORD`；默认分支构建后按本次 chart 和镜像版本部署。生产保持 `HELM_DEBUG=false`，检查 job 是否实际输出 `STATUS: deployed`。
- **备份和恢复：** 升级前分别备份 MySQL 和挂载的 `/app/data`（含原始管理员文件），保管 Secret 并验证备份可恢复。`helm history duty-scheduling -n nic-attendance` 查看版本；回滚 release 不会回滚数据库。默认 `keepDataOnUninstall: true` 保留应用 PVC 与 chart 生成的 Secret，不能代替备份。重装时保留原命名空间、release 名和凭据。
