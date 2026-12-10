# KubeDesk

[KubeDesk](https://github.com/suka233/kubedesk)（积木远程）的懒猫微服 LPK v2 打包。

自托管、端到端加密的远程桌面服务器：一个 Rust 服务同时提供管理后台、网页控制端、
访客连接页、设备注册与连接计划。

## 部署

部署向导会生成一个管理密码（必填项，不可跳过）。

- 账号：`admin`
- 密码：向导中显示的值

打开应用会进入管理后台（`/admin`），用上面的账号密码登录。

## 入口

| 入口 | 路径 | 用途 |
|------|------|------|
| 管理后台 | `/admin` | 管理员登录、登记设备、连接计划、访客链接 |
| 远程控制 | `/web` | 在浏览器里操作被控设备 |

访客链接形如 `/g/{code}`，可以分享给懒猫体系外的人，对方打开即可连接。

## 说明

- 客户端优先尝试 QUIC。懒猫只转发 HTTP/WebSocket，没有对外发布 UDP 端口，
  因此首次连接会等约 3 秒后回退到 WebSocket，之后同一目标直接走 WebSocket。
- 上游响应头带 `frame-ancestors: none` 与 `x-frame-options: DENY`，
  所以页面不能被嵌入 iframe，需在新窗口/标签页打开。
- 管理白名单放宽为全网，否则经网关转发的请求只能扫码登录，网页后台不可用。
- 数据保存在 `/lzcapp/var/kubedesk`，升级不丢失。
- 镜像以 UID 65532 运行，`setup_script` 会在启动前把数据目录改成该身份。

## 发布

`.github/workflows/lazycat.yml` 只在手动触发或每周四定时运行，不使用 `push`。
镜像通过 `delivery.mode: lazycat` 由 Action 复制到懒猫镜像仓库，发布到喵喵商店。

上游版本 tag 不带 `v` 前缀（`0.1.4`、`0.1.3`……），`tag_regex` 只接受三段版本号。
