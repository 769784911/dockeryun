# dockeryun

NAS 一键部署脚本 —— 镜像全部来自阿里云私有仓库（不走 Docker Hub）。

## 用法

国内网络用 jsDelivr 或 ghfast 镜像（实测可用）：

```bash
# ① jsDelivr CDN（推荐）
curl -sL https://cdn.jsdelivr.net/gh/769784911/dockeryun@main/dockeryun.sh -o /tmp/dockeryun.sh && sudo bash /tmp/dockeryun.sh

# ② ghfast 代理
curl -sL https://ghfast.top/https://raw.githubusercontent.com/769784911/dockeryun/main/dockeryun.sh -o /tmp/dockeryun.sh && sudo bash /tmp/dockeryun.sh

# ③ 能直连 GitHub 的话
curl -sL https://raw.githubusercontent.com/769784911/dockeryun/main/dockeryun.sh -o /tmp/dockeryun.sh && sudo bash /tmp/dockeryun.sh
```

也可以直接 clone 下来跑：

```bash
git clone https://github.com/769784911/dockeryun.git
cd dockeryun && sudo bash dockeryun.sh
```

## 部署前必读：需要先登录镜像仓库

脚本里的镜像都在**私有仓库**里，直接 pull 会报 `unauthorized`。

启动后**只需要输入固定密码**（用户名已内置在脚本里）：

```
请输入固定密码: ****
```

密码在控制台 → 容器镜像服务 → 访问凭证 页面设置/查看。

也可以提前手动登录（之后脚本会跳过）：

```bash
sudo docker login crpi-j9rp3r7j1xd7m3sw.cn-beijing.personal.cr.aliyuncs.com -u <用户名>
```

或者用环境变量免交互：

```bash
ACR_USER=<用户名> ACR_PASS=<固定密码> sudo -E bash dockeryun.sh
```

## 包含的服务（9 种）

| 服务 | 镜像 |
|---|---|
| Jellyfin | `crpi-j9rp3r7j1xd7m3sw.cn-beijing.personal.cr.aliyuncs.com/yunnas/jellyfin:latest` |
| Emby | `…/yunnas/embyserver:latest` |
| qBittorrent | `…/yunnas/qbittorrent:latest` |
| NASTools | `…/yunnas/nas-tools:latest` |
| Portainer CE | `…/yunnas/portainer-ce:latest` |
| AList | `…/yunnas/alist:latest` |
| IYUU Plus | `…/yunnas/iyuuplus:latest` |
| Hugo | `…/yunnas/hugo:latest` |
| Clash Premium | `…/yunnas/clash-premium:latest` |

完整镜像地址前缀：

```
crpi-j9rp3r7j1xd7m3sw.cn-beijing.personal.cr.aliyuncs.com/yunnas/
```

## 端口规则

外部端口 = `40000 + 容器内端口`。例如 Jellyfin 的 8096 → 访问 `http://NAS_IP:48096`。

## 镜像从哪来

这些镜像是通过 [docker_image_pusher](https://github.com/769784911/docker_image_pusher) 从 Docker Hub 同步到阿里云的，每月 6 号自动更新一次。

## 说明

- 脚本会修改本机 Docker（创建容器、写 compose 文件），执行前请确认要部署的目录
- 部署根目录默认 `/vol1/1000/docker`，可以直接回车使用
- 卸载某个服务：`cd <部署目录>/<服务名> && sudo docker compose down`
