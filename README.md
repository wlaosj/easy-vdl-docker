# 🚀 Easy-VDL 综合媒体资源管理平台

<table>
  <tr>
    <td><img src="https://img.shields.io/badge/📅%20已持续维护-519天-brightgreen?style=flat-square" alt="已持续维护"></td>
    <td><a href="https://hub.docker.com/r/easynashub/easy-vdl"><img src="https://img.shields.io/docker/pulls/easynashub/easy-vdl?style=flat-square&color=orange" alt="Docker Pulls"></a></td>
    <td><img src="https://img.shields.io/badge/Platform-x86_64-blue?style=flat-square" alt="Platform Support"></td>
    <td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
  </tr>
</table>

**一款集全平台解析订阅、直播录制、AI 实时同传、高光智能剪辑、GPU 硬件加速与媒体服务器联动的可视化内容管理平台。**

[功能特点](#-功能特色) • [极速部署](#-极速部署) • [上手指南](#-三步上手指南)

---

## 🌟 功能特色

* **🎬 全平台解析与订阅归档**：支持主流短视频、长视频社区及海外开放流媒体（YouTube、X、Instagram 等），兼顾**单链接/图文图集即贴即下**与**创作者主页、合集定时增量订阅**。
* **🔴 直播自动录制与弹幕回放**：智能轮询开播状态，开播即录、停播自动转码；同步采集实时弹幕流（支持跑马灯/列表双模式），内置播放器回放时音画与历史弹幕毫秒级同屏还原。
* **🌐 AI 实时同传与双语字幕**：针对外语直播与海外媒体，支持实时音频流语音识别与 AI 低延迟同传翻译，同屏渲染流式双语字幕，彻底打破生肉观看壁垒。
* **🤖 AI 高光切片与智能摘要**：基于直播弹幕热度与情感分析**自动提取高光片段**，接入大语言模型（如 DeepSeek）自动生成标题与摘要，一键打包导出剪辑素材。
* **🖥️ 内置可视化扫码登录**：集成免客户端 Web 图形化验证终端（noVNC），网页内直接扫码或完成验证即可自动提取并保活平台凭证，彻底告别手动抓包填 Cookie。
* **⚡ GPU 硬件加速与负载监控**：支持 Intel/AMD 核显（QSV/VAAPI）与 NVIDIA 显卡硬件加速转码及实时负载仪表盘，无需第三方播放器即可在网页端流畅点播原盘媒体。
* **🍿 完美联动 Emby / Jellyfin**：归档时自动生成符合媒体服务器标准的 NFO 元数据、创作者信息与精美海报墙，无缝挂载至家庭私有云影音库。
* **🔔 全渠道通知与 TG 2GB 直传**：支持企业微信机器人、Telegram Bot、Server酱³、Bark 实时推送；内置 MTProto 代理直连，支持向 Bot 传输最大 **2GB** 媒体文件并自动转存本地。

---

## ⚡ 极速部署

支持 **x86_64** (amd64) 架构设备（如 Intel / AMD 处理器的各类群晖、威联通、Unraid、TrueNAS 等 NAS 及服务器硬件）。

### 推荐：使用 Docker Compose 一键部署

> ⚠️ **网络模式要求（请使用默认 Bridge 桥接模式）**：
> 本镜像内置独立 PostgreSQL 数据库与 Web 引擎，请保持默认 **Bridge 模式**（`-p 888:80`）；**切勿使用 Host 模式（`network_mode: host`）**，以免与宿主机 `80` 或 `5432` 端口冲突导致启动失败。

在您存放数据的目录下创建 `docker-compose.yml`，复制以下内容并运行 `docker compose up -d`：

```yaml
services:
  easy-vdl:
    image: easynashub/easy-vdl:latest
    container_name: easy-vdl
    ports:
      - "888:80"                      # 888 为外部访问端口，可按需修改
      - "8001:8001"                   # 企业微信 Bot 回调端口（可选）
    mem_limit: 4g                     # 推荐 4G（若硬件内存充裕且有高并发录制/转码需求，建议 6G~8G）
    shm_size: 1gb                     # 推荐分配 1G 共享内存，提升内置有头浏览器与数据库并发性能
    # 【Intel/AMD 核显硬件加速映射（默认开启；无核显的纯 CPU 服务器请注释此项）】：
    devices:
      - /dev/dri:/dev/dri
    # 【NVIDIA 显卡硬件加速映射（注释上方 devices，取消下方注释）】：
    # deploy:
    #   resources:
    #     reservations:
    #       devices:
    #         - driver: nvidia
    #           count: all
    #           capabilities: [gpu]
    cap_add:
      - PERFMON                       # GPU 仪表盘监控负载支持
    volumes:
      - ./downloads:/app/downloads    # 视频与媒体下载保存路径
      - ./logs:/app/logs              # 程序运行日志
      - ./database:/app/database      # 数据库与全局配置路径
    environment:
      - EASY_VDL_PORT=80
      - PUID=1000                     # 推荐修改为您宿主机用户的 UID/GID，防止出现 Permission denied 错误
      - PGID=100
      - EASY_VDL_ADMIN_USERNAME=admin # 预设管理员用户名
      - EASY_VDL_ADMIN_PASSWORD=admin123456 # 预设管理员密码
      - TZ=Asia/Shanghai
    restart: unless-stopped
```

#### 💡 传统的 Docker Run 部署指令

```bash
# x86_64 - Intel/AMD 核显（支持硬解与 GPU 监控；无核显服务器请移除 --device=/dev/dri:/dev/dri）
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

# x86_64 - NVIDIA 显卡（需提前安装 nvidia-container-toolkit）
docker run -d --name easy-vdl -p 888:80 -p 8001:8001 \
  --memory=4g --shm-size=1g \
  --gpus all \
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

## ⚙️ 环境变量与存储说明

| 变量名 | 说明 | 默认值 | 推荐/必选 |
| :--- | :--- | :--- | :--- |
| `EASY_VDL_PORT` | 容器内部的服务端口 | `80` | 保持 `80` |
| `PUID` / `PGID` | 读写挂载目录的用户 UID/GID | `1000` / `1001` | 推荐匹配宿主机用户实际 ID（如 `1000` / `100`） |
| `EASY_VDL_ADMIN_USERNAME` | 默认管理员账号 | `admin` | 必选 |
| `EASY_VDL_ADMIN_PASSWORD` | 默认管理员密码 | `admin123456` | 必选（建议修改） |
| `SNIFFER_LICENSE_KEY` | 高级功能授权密钥 | 无 | 可选（支持启动后在网页端直接激活） |
| `TZ` | 系统时区 | `Asia/Shanghai` | 推荐 |

> 💾 **存储挂载建议**：`/app/downloads` 推荐挂载至机械硬盘或大容量 NAS 存储池；`/app/database` 与 `/app/logs` 强烈推荐挂载至 **SSD 固态硬盘**，保障 PostgreSQL 高频读写流畅度并避免机械盘频繁唤醒。

---

## 📖 三步上手指南

### 1️⃣ 登录控制台
浏览器访问 `http://服务器IP:888`，使用预设的管理员账号密码登录。

> 💡 **免客户端图形化扫码**：Web 端已内置全功能 noVNC，平台扫码与滑块人机验证直接在网页弹窗内完成，无需在宿主机额外暴露 5900 端口。

### 2️⃣ 激活高级特性（免重启）
进入 **「系统设置」➔「授权设置」**，粘贴授权密钥并点击 **「保存并验证」**，即可秒级解锁自动化订阅调度、直播持续守护、AI 实时同传与高光切片等专业特性，全程无需重启容器。

### 3️⃣ 开始解析与订阅
* **单链即贴即下**：在首页粘贴分享文案或媒体链接，一键解析下载视频与高清图集。
* **创作者订阅**：在「订阅」页添加创作者主页或合集，按自定义周期全自动增量同步。
* **直播监控录制**：在「直播」页添加直播间地址，全天候监控开播状态，开播即录、停播自动转码归档。

> 💬 **交流与支持**：部署完成后，可点击 Web 控制台顶部常驻入口加入官方交流社群。

---

## ⚖️ 免责声明

> 1. **技术中立性**：本项目为通用的个人媒体资源管理与私有云自动化工具，旨在帮助用户对其拥有合法访问权限的媒体内容进行本地整理、格式转换、AI 辅助摘要与家庭私有云（NAS）离线归档。
> 2. **合规使用原则**：本软件仅供**个人学习、研究与合理使用**。用户在使用本软件过程中，应严格遵守所在国家/地区的法律法规，尊重各媒体平台的服务条款（ToS）及内容创作者的著作权与知识产权。**严禁将本软件用于任何商业转售、批量非法采集、侵权盗版或侵犯第三方合法权益的行为。**
> 3. **免责条款**：软件作者不提供任何内容托管或破解服务，不对用户因不当使用本软件或其衍生工具而产生的任何直接或间接法律责任承担连带责任。使用本软件即视为您已完全知悉并无保留同意此免责声明。

---

*软件作者：bigv | 用心服务，带给您高效而优雅的媒体资源管理体验*
