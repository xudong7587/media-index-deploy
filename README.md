<p align="center"><img src="assets/media-index-icon.png" alt="MediaIndex" width="150" /></p>

# MediaIndex

MediaIndex 是为个人 NAS 设计的**自托管网盘媒体自动化中心**。你可以在同一页核对夸克与 115 的候选文件，选好版本和目录，让 MediaIndex 完成转存、命名、生成 STRM 和请求 Emby 刷新。打开任务详情，就能看到进度和入库通知的发送结果。

[![GHCR](https://img.shields.io/badge/GHCR-media--index-2f8f8c?style=flat-square)](https://github.com/users/xudong7587/packages/container/package/media-index)
[![Version](https://img.shields.io/github/v/release/xudong7587/media-index-deploy?style=flat-square&color=6d7cff)](https://github.com/xudong7587/media-index-deploy/releases/latest)
![Docker](https://img.shields.io/badge/deploy-Docker-2496ed?style=flat-square)
![License](https://img.shields.io/badge/license-GPL--3.0-111827?style=flat-square)

[官方网站](https://dunn.fun/mediaindex/) · 📖 **[使用手册](docs/USAGE.md)** · 🐳 **[Docker Compose](docker-compose.yaml)** · 📦 **[最新发布](https://github.com/xudong7587/media-index-deploy/releases/latest)** · 📝 **[更新日志](CHANGELOG.md)** · 📜 **[免责声明](DISCLAIMER.md)**

## 特点与优势

- **从榜单、搜索或链接开始**。在发现页选择 TMDB 或豆瓣推荐，打开作品时用 TMDB 核对资料。可以在 PanSou 搜索候选资源，也可以直接提交已有链接。
- **剧集分享可选择季号**。先确认作品，再选择已有季或手动新增季；系统核对本次分享的文件，目标目录按命名规则生成。
- **夸克与 115 可以并存**。在作品详情的「核对与转存」中，按网盘对照候选资源、自动 STRM 状态和保存位置。可以单独转存，也可以同时提交到两个网盘。
- **已有媒体库也能按规则整理**。选好目录，先预览新旧文件名和路径，确认后再执行。可以保留原名、校正季集，或只补建缺少的 STRM。任务中断后，可在任务中心从已核验的断点继续整理。
- **随时找到待确认的资源**。点右上角「任务」或「通知」里的「待确认」，就能查看各网盘的候选。点任务编号核对原任务和文件，确认后再执行。
- **剧集可自动追更，也可逐集换源**。在搜索结果卡片上选择季度和目标网盘，系统会核对目标库里的作品和季集。文件改名或季目录从 `Season 1` 改为 `Season 01` 后，能确认已有的集仍会跳过。需要换版本时，可在追更卡片指定分集和源文件，核验后按网盘配置更新 STRM。
- **搜索与频道独立配置**：PanSou 聚合搜索与 TG 频道追踪分开管理；频道可独立设置正向词、反向词、转存开关和云下载分类。
- **从通知查看入库进度**。带任务编号的通知直接打开对应记录，分步显示 STRM 生成、Emby 刷新和通知结果。看完可返回原列表。播放通知优先显示进度，媒体简介按需展开。支持企业微信、Telegram、剧集汇总、每日运行报告和免打扰。
- **桌面和手机都能用**。桌面顶部和手机底栏都能直达发现、订阅与追更、网盘工作台。Android 用户可在支持安装的浏览器中将 MediaIndex 添加到主屏幕。卡片和底栏可分别调整圆角与不透明度。液态玻璃底栏图标默认跟随深浅模式，也可在「外观 → 主按钮微调」开启「图标随背景变色」。

你仍然决定使用哪个来源、保存到哪里、哪些任务可以自动运行；系统执行重复工作，并把不确定的结果交还给你确认。MediaIndex 不提供影视资源、分享链接、账号或第三方服务。

## 工作流程

| 使用场景 | 流程 |
| --- | --- |
| 已确认媒体身份和候选资源 | 发现／追更／愿望单 → 资源核验 → 分类命名与转存 → 正式媒体库 → STRM → Emby。磁力等下载任务先完成云下载，再核验整理。 |
| 现成链接、频道资源或外部下载文件 | 链接／频道／外部投递 → 云下载暂存目录 → 匹配改名与整理 → 正式媒体库 → STRM → Emby。关闭整理开关时停在暂存区。 |
| 外部工具已经完成整理 | Webhook → 核对来源网盘与授权目标 → 定点增量 STRM → Emby 刷新。 |
| 网盘中已有媒体目录 | 选择 STRM 来源目录与处理范围 → 首次全量扫描 → 按需预览和确认整理 → 后续增量或定时维护。 |

入库后，Emby 或播放器通过 STRM 访问独立播放入口，再获取网盘直链或范围转发。任务、通知与日志持续记录各环节结果。

需要跨盘补齐时，可在 **跨盘转存** 中选择 OpenList 或 CD2。夸克到 115 自动补齐会先核对缺集，合并视频仅缺部分集时请单独选择缺集资源。

从夸克复制到 115 时，若 CD2 已缓存源文件的可信 SHA-1，MediaIndex 会直接尝试 115 秒传。若 115 要求普通上传，MediaIndex 会在原会话中分段传输，复用已读的校验数据。没有可用缓存时，由 CD2 在一条原生复制任务中完成预处理和传输。

## 部署前准备

MediaIndex 适合拥有 NAS 或常驻 Docker 环境、使用夸克或 115 保存合法授权媒体，并希望维护个人媒体库的用户。

| 项目 | 用途 |
| --- | --- |
| Docker 与 Docker Compose | 运行服务；镜像支持 `linux/amd64` 和 `linux/arm64`，不支持 32 位 ARM。 |
| 持久化目录 | 保存数据库、设置、缓存、任务数据和 STRM。 |
| 夸克或 115 账号 | 使用网盘转存、整理和播放时，至少连接一个。 |
| TMDB API | 用于影视搜索、作品核对、详情、季集信息与播出状态。选择豆瓣推荐后，打开作品详情仍需配置 TMDB。 |
| PanSou | 可选，用于站内聚合搜索。 |
| Emby | 可选，用于媒体库扫描、展示与播放。 |
| OpenList、CD2、企业微信或 Telegram | 可选，用于跨盘复制、通知或消息交互。 |

## Docker Compose 部署

### 1. 下载部署文件

```sh
mkdir -p media-index/data media-index/downloads media-index/strm
cd media-index
curl -fL https://raw.githubusercontent.com/xudong7587/media-index-deploy/main/docker-compose.yaml -o docker-compose.yaml
```

也可直接下载 [docker-compose.yaml](docker-compose.yaml)，在 NAS 的容器管理器中创建 Compose 项目。镜像使用 `ghcr.io/xudong7587/media-index:latest`，Docker 自动选择宿主对应的架构；需要固定版本时，把 `latest` 替换为 [Release](https://github.com/xudong7587/media-index-deploy/releases) 中实际发布的镜像版本标签。

### 2. 修改账号、端口与挂载

启动前编辑 `docker-compose.yaml`：

- 修改 `MEDIA_USER` 和 `MEDIA_PASS`，设置独立的强密码。网页中的第三方服务设置保存在持久化数据中，管理账号由部署配置提供。
- `8000:8000` 是管理面板；`8097:8097` 是 STRM/302 播放入口。端口冲突时修改映射左侧，管理与播放反向代理分别指向对应端口。
- `./data:/app/data` 保存数据库、设置、缓存和任务状态；`./downloads:/downloads` 是本地下载目录；`./strm:/strm` 保存生成的 STRM 及相关文件。
- 将 `./strm` 对应的宿主目录挂载给 Emby 扫描，并确认 MediaIndex 对输出目录有写权限。按实际目录权限设置 `PUID` / `PGID`。

### 3. 启动

```sh
docker compose up -d
docker compose ps
```

在局域网打开 `http://<NAS地址>:8000`，使用刚设置的账号登录。如果已配置 HTTPS 站点根地址，请直接收藏该入口。完成网盘、目录及相关服务配置后，即可使用对应的转存、整理和播放功能。

### 可选：搜索服务与网络代理

Compose 内附带注释形式的 PanSou 服务示例；需要时按文件说明启用，也可连接已有 PanSou。相同 Compose 网络中的服务可通过服务名连接，例如 `http://pansou:8888`。

外部服务无法直连时，在 **全局设置 → 网络代理** 填写容器可访问的代理地址，例如 `http://<代理主机地址>:7890`，并测试连接。代理软件需允许局域网连接；容器内的 `127.0.0.1` 指向容器自身。

也可使用 Compose 中的 `PROXY_URL`、`HTTP_PROXY`、`HTTPS_PROXY` 和 `NO_PROXY`。网页保存的代理配置优先于同名启动默认值；内网服务应按实际网络保持直连。

## 第一次使用

1. **连接网盘**：在 **网盘工作台 → 网盘链接** 中接入夸克或 115。扫码保存后会验证播放授权，网盘卡片也可以查看连接和播放结果，或单独重试播放验证。
2. **配置影视资料和搜索**：在 **全局设置** 配置 TMDB，默认地址访问不通时可切换到 `api.tmdb.org`。资源搜索和频道追踪分别在 **网盘工作台 → 资源获取** 配置 PanSou 与 TG。
3. **确认目录规则**：设置正式媒体库、云下载暂存目录、分类路径和命名偏好。在 **网盘工作台 → 转存和整理规则** 可保存 `/电视剧/美剧` 等常用目录，也可在作品详情为每次转存选择目录。
4. **完成一次小范围入库**：从 **发现** 选择一部熟悉的电影，核对标题、年份、候选文件和最终保存目录，再提交并查看任务回执。
5. **接通播放**：在 **STRM 与 302** 配置来源目录、输出目录和播放器可访问的地址，仅选择要处理的范围；连接 Emby，确认扫描和播放正常。网盘授权更新后，下次播放会使用新凭据，已有 STRM 无需重建。115 播放取链使用独立通道，连续换片时可直接向网盘请求播放地址。
6. **逐项开启自动化**：再按需启用智能追更、愿望单、频道转存、定时 STRM、通知或跨盘补偿。删除联动需单独确认；115 与夸克的执行开关相互独立。

完整操作请看 **[使用手册](docs/USAGE.md)**。部署后，桌面端从右上角打开「使用手册」，手机端从「更多」进入。可在 **全局设置 → 链路概览** 核对配置和流程。

## 常用场景

| 目标 | 操作入口与要点 |
| --- | --- |
| 找电影、剧集、动漫与综艺 | 「发现」默认打开豆瓣，浏览器会记住你选择的来源。横幅优先加载豆瓣大图，缺少清晰横图时尝试用已配置的 TMDB 补图。可在搜索栏旁切换到 TMDB。 |
| 搜索和保存短剧 | 在发现页按剧名查找剧集，从 PanSou 和已索引的 TG 频道候选中选择资源，核对分集后转存或加入智能追更。 |
| 处理现成链接 | 提交夸克、115、磁力、ED2K 或 HTTP 链接，按入口选择云下载暂存或已确认身份的入库流程。 |
| 持续补齐连载 | 在「订阅与追更」查看各网盘已存进度，按作品设置追更时间。手动补集按所选季度与集数核对文件。后续已补齐且核验通过的旧候选会从[待确认列表](docs/USAGE.md#63-待确认)移出，任务历史保留。 |
| 等待暂时没有资源的作品 | 加入愿望单，保留媒体身份并等待后续搜索。候选不确定时继续人工确认。尚有未播剧集时保留后续检查，无需转存时跳过完成通知。 |
| 自动接收频道资源 | 在资源获取中添加 TG 频道，配置过滤和转存方式；实时接收需 Bot 加入频道，只接收加入后的新帖。 |
| 整理已扫描的视频 | 在「网盘工作台 → 转存和整理规则」保存命名规则，再点「按规则整理」。先选一个小目录，核对预览后确认。在[任务中心](docs/USAGE.md#55-任务中心)查看进度或停止整理。需要接着处理时，在原任务上点「继续」。只有通过核验且仍有剩余文件的批次才会显示这个按钮。 |
| 手动跨盘复制 | 配好 CD2 后，从「网盘工作台 → 网盘链接」选择夸克到 115 或 115 到夸克。自动补齐仍从夸克到 115。 |
| 维护已有媒体库 | 选择 STRM 来源内要扫描的一级子目录，再运行全量或增量扫描。在媒体服务器页面查看 Emby 媒体库、播放会话和最近入库，在封面工坊选择风格，先预览单库效果，再按需替换封面。 |
| 用手机查看进度 | 接通企业微信或 Telegram 后，可接收入库结果和待确认消息，按消息中的编号确认入库或跳过作品。 |
| 清理任务和通知列表 | 在「任务」或「通知」中点清空，核对范围后再确认。清空任务只隐藏已结束的记录，保留媒体、追更和执行回执。清空站内通知不影响外部消息。 |
| 排查未完成任务 | 右上角「任务」可按类型和状态筛选，进入任务中心时保留筛选。打开详情，按编号和网盘区分同名任务，点「查看完整记录」核对具体步骤。 |

## 更新与备份

将 [upgrade.py](scripts/upgrade.py) 放到现有 Compose 部署目录，在 NAS、Linux 或 macOS 的 Docker 宿主机上运行。需要 Python 3.8 或更新版本和 Docker Compose。 [下载脚本](https://raw.githubusercontent.com/xudong7587/media-index-deploy/main/scripts/upgrade.py)

```sh
python3 upgrade.py
```

脚本先生成 SQLite 一致性备份并完成完整性检查，再用目标镜像在隔离副本上验证数据库升级。预检通过后才重建 MediaIndex，数据继续使用原挂载。数据库检查失败时，原容器保留，终端会显示恢复步骤。升级记录及备份说明见 [使用手册](docs/USAGE.md#14-升级备份与恢复)，版本变化见 [更新日志](CHANGELOG.md)。

## 隐私与免责声明

MediaIndex 是个人学习、技术研究与自托管自动化工具，不内置或提供影视资源、网盘分享链接、提取码、账号、Cookie 或规避版权保护的能力。相关搜索、转存、下载、整理、STRM 和删除操作由使用者自行配置账号与第三方服务后触发。

豆瓣、TMDB、PanSou、网盘、OpenList、Emby 等均为独立第三方或用户自部署服务，项目不保证其内容来源、版权状态、准确性、安全性或持续可用性。使用者须确保拥有相关内容的合法访问和使用权，并遵守所在地法律法规、著作权规定及服务条款，禁止用于盗版传播、未经授权分享或其他违法用途。

账号凭据、配置、数据库与缓存属于部署者的私有数据。反馈问题时请隐藏 Cookie、Token、Webhook 密钥、播放链接、真实地址、设备和个人目录信息；不要公开完整配置、数据库或未脱敏截图。对外提供管理入口时应自行配置合适的访问控制。

请自行评估并承担第三方服务费用、账号限制、误操作、数据丢失、隐私泄露及版权纠纷等风险。完整条款见 [DISCLAIMER.md](DISCLAIMER.md)。

## 许可与致谢

MediaIndex 采用 [GNU General Public License v3.0](LICENSE)。第三方组件及其许可证见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。

感谢 [Cp0204/quark-auto-save](https://github.com/Cp0204/quark-auto-save)、[tgtodriver](https://github.com/Tech-Solutions-Group/tgtodriver)、[MoviePilot](https://github.com/jxxghp/MoviePilot)、MoviePilot 社区的 115 STRM 助手及相关插件作者，以及 [fish2018/pansou](https://github.com/fish2018/pansou)、OpenList、TMDB 与相关开源项目贡献者。
