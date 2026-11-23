# GDUTNIC 排班签到使用手册

第一次试用，建议走一遍「启动服务 → 建立管理员 → 生成本周班次 → 用成员账号核对排班」。已有账号的成员可以直接从成员指南开始。

| 我想做什么 | 从这里开始 | 做完应该看到什么 |
|---|---|---|
| 在自己的机器试用 | [本地安装](Installation) | 数据库就绪，浏览器能打开成员登录页和独立管理入口 |
| 配置数据库、登录和签到网络 | [应用配置](Configuration) | 登录回调回到正确域名，签到判断使用成员出口 IP |
| 部署到集群或升级版本 | [Helm 生产部署](Deployment) | Deployment 就绪、HTTPS 可访问、数据可持久保存 |
| 查班、签到、登记外勤 | [成员指南](Members) | 看到自己的班次、签到结果或外勤确认状态 |
| 排第一周的班、核对考勤 | [管理员指南](Administration) | 成员能看到已生成的班次，管理端能核对记录 |

本文使用示例域名和地址，不含生产配置。项目源代码：[GitLab](https://git.gdutnic.com/andyzhang32767/gdutnic-duty-scheduling) · [GitHub](https://github.com/gdut-network-manager/gdutnic-duty-scheduling)。应用内的「关于」页另有随版本更新的逐项功能说明。
