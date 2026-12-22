# Easy-VDL

**全能私有化流媒体归档与 AI 内容工作站（Docker 部署）**

集全平台解析订阅、直播自动录制与弹幕回放、AI 实时双语同传、弹幕高光智能切片、GPU 硬件加速、Emby/Jellyfin 媒体库联动及多端生态于一体的本地私有媒体管理工具。

[![Docker Pulls](https://img.shields.io/docker/pulls/easynashub/easy-vdl?style=flat-square&color=2563EB)](https://hub.docker.com/r/easynashub/easy-vdl)
[![Platform](https://img.shields.io/badge/Platform-x86__64-0F172A?style=flat-square)](https://hub.docker.com/r/easynashub/easy-vdl)
[![Docker Image](https://img.shields.io/badge/Docker%20Hub-easynashub%2Feasy--vdl-2496ED?style=flat-square)](https://hub.docker.com/r/easynashub/easy-vdl)

<p align="center">
  <img src="./assets/easy-vdl-poster.jpg" alt="Easy-VDL 全功能介绍海报" width="560" />
</p>

> 本仓库为 Easy-VDL 官方 Docker 部署文档与问题反馈仓库，不包含业务源码。镜像分发地址统一为 [`easynashub/easy-vdl:latest`](https://hub.docker.com/r/easynashub/easy-vdl)。

---

## 核心功能

- **全平台解析与增量订阅**：单链接与图文图集即贴即下，支持创作者主页、合集与歌单（含 X 博主视频、网易云歌单等）定时增量巡检与分级调度。
- **直播自动录制与弹幕回放**：智能轮询开播状态，开播即录、停播自动转码；同步采集实时弹幕流，内置播放器毫秒级音画弹幕同屏还原。
- **AI 实时同传与高光切片**：外语直播与海外媒体低延迟语音识别 + 流式双语字幕；基于弹幕热度提取高光片段，接入大语言模型生成标题与摘要。
- **GPU 硬件加速与影音库联动**：支持 Intel/AMD 核显（QSV/VAAPI）与 NVIDIA 显卡硬解转码及实时负载监控；自动生成 NFO 元数据与海报墙，无缝对接 Emby / Jellyfin。
- **可视化保活与全渠道推送**：内置 Web 图形化验证终端（noVNC）直接扫码登录并保活凭证；支持企业微信、Bark、Server酱³ 实时通知，以及私有 Telegram Bot 最高 2GB 文件直传转存。
- **多端协同与 AI 原生接入**：提供 Web 控制台、Easy-VDL Mobile 移动端 App 与跨平台命令行工具（`evdl`），支持 API Token 签发与一键接入自动化工作流。

---

## 极速部署（x86_64）

适用设备：群晖、威联通、Unraid、TrueNAS 等 **x86_64 (amd64)** 架构 NAS 与 Linux 服务器。

> **网络模式提示**：镜像内置独立 PostgreSQL 数据库与 Web 服务，请保持默认 **Bridge 桥接模式**（如 `-p 888:80`），切勿使用 `network_mode: host`，以免与宿主机 `80` / `5432` 端口冲突。

### 方式一：Docker Compose（推荐）

下载本仓库的 [`docker-compose.yml`](./docker-compose.yml) 到部署目录后执行：

```bash
docker compose up -d
```

启动后访问 `http://<你的设备IP>:888` 即可进入 Web 控制台。

### 方式二：Docker Run

```bash
# Intel / AMD 核显（纯 CPU 服务器可移除 --device=/dev/dri:/dev/dri）
docker run -d --name easy-vdl -p 888:80 -p 8001:8001 \
  --memory=4g --shm-size=1g \
  --device=/dev/dri:/dev/dri \
  --cap-add PERFMON \
  -v $(pwd)/downloads:/app/downloads \
  -v $(pwd)/logs:/app/logs \
  -v $(pwd)/database:/app/database \
  -e EASY_VDL_PORT=80 -e PUID=1000 -e PGID=100 -e TZ=Asia/Shanghai \
  -e EASY_VDL_ADMIN_USERNAME=admin -e EASY_VDL_ADMIN_PASSWORD=admin123456 \
  --restart unless-stopped \
  easynashub/easy-vdl:latest
```

---

## 常用环境变量

| 变量名 | 说明 | 默认值 |
| :--- | :--- | :--- |
| `EASY_VDL_PORT` | 容器内服务监听端口 | `80` |
| `PUID` / `PGID` | 挂载目录读写用户 UID / GID（建议匹配宿主机） | `1000` / `100` |
| `EASY_VDL_ADMIN_USERNAME` | 初始管理员用户名 | `admin` |
| `EASY_VDL_ADMIN_PASSWORD` | 初始管理员密码（建议部署后修改） | `admin123456` |
| `TZ` | 容器时区 | `Asia/Shanghai` |

---

## 升级与维护

- **在线热更新**：容器内置在线热更新机制，支持双源（Gitee / Cloudflare R2）检测与闲时（默认 `03:00-06:00` 且 0 录制/0 下载）静默更新，也可在 Web 设置页手动一键更新。
- **底座镜像更新**：

```bash
docker compose pull && docker compose up -d
```

---

## 问题反馈

遇到部署、硬件加速、订阅检测或使用问题，欢迎前往 [Issues](https://github.com/wlaosj/easy-vdl-docker/issues) 提交反馈，并附上：
1. 设备型号与系统版本（群晖 / Unraid / 威联通 / Linux）；
2. 容器版本与相关报错日志（`/app/logs/easy-vdl.log`）。

---

## 合规与免责声明

- **工具定位**：本项目严格定性为**通用网络流媒体中立下载与本地私有资产管理工具**，仅供个人学习、备份与合法授权内容归档使用。
- **账号安全提示**：针对需登录访问的站点，请由用户自行提供合法账号凭证（Cookie / Token）；**建议使用小号配置凭证以降低风控风险，切勿使用主力账号**。
- **责任边界**：请遵守所在地法律法规及目标平台服务条款，因个人不当使用产生的法律与账号风险由使用者自行承担。
