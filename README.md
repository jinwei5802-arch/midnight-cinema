# 午夜私映

午夜私映是一款可自托管的成人向视频管理软件。用小歆账号登录后，可以导入自己的媒体目录，在片库里浏览、整理和播放视频。首次使用时先添加自己的视频目录。

## 下载

下表是 v1.1.3 的四端安装包。可用 [SHA256SUMS.txt](https://github.com/jinwei5802-arch/midnight-cinema/releases/download/v1.1.3/SHA256SUMS.txt) 校验文件，也可在 [GitHub Releases](https://github.com/jinwei5802-arch/midnight-cinema/releases/latest) 查看发行说明。首次安装可接着看[详细使用说明](#详细使用说明)。

| 版本 | 直接下载 | 使用方式 |
| --- | --- | --- |
| Windows x64 | [下载 ZIP](https://github.com/jinwei5802-arch/midnight-cinema/releases/download/v1.1.3/midnight-cinema-1.1.3-windows-x64.zip) | 解压后运行 `Xiaoxin.Media.exe`，需要 Microsoft Edge WebView2 Runtime。 |
| NAS x64 | [下载 Docker Compose 包](https://github.com/jinwei5802-arch/midnight-cinema/releases/download/v1.1.3/midnight-cinema-1.1.3-nas-x64.tar.gz) | 用包内的 Docker Compose 启动，在浏览器打开自己的 NAS 影院地址。 |
| Android | [下载 APK](https://github.com/jinwei5802-arch/midnight-cinema/releases/download/v1.1.3/midnight-cinema-1.1.3-android.apk) | 支持 Android 8.0 及以上。首次打开可直接注册或登录小歆账号，或直接连接已部署的影院地址。 |
| Linux x64 服务器 | [下载服务端压缩包](https://github.com/jinwei5802-arch/midnight-cinema/releases/download/v1.1.3/midnight-cinema-1.1.3-linux-x64.tar.gz) | 解压后运行 `./start.sh`，默认在本机 18080 端口提供服务。 |

Windows 遇到片源编码不受 WebView2 支持时，可以从 [mpv 官方发布页](https://github.com/mpv-player/mpv/releases/tag/v0.42.0) 下载 Windows x64 LGPL 版 libmpv，把 `libmpv-2.dll` 放在程序旁边。

### QQ 交流群

[点击加入午夜私映交流群](https://qm.qq.com/q/l7Ij3MPxU4)（群号 **837264769**）。安装、登录或播放遇到问题，可以在群里 @群主，注明使用平台、软件版本，并附上报错截图。

<details>
<summary>用手机 QQ 扫码加群</summary>

<img src="docs/qq-group-837264769.png" alt="午夜私映交流群的入群二维码，群号 837264769" width="240">

</details>

## 标准版与会员

标准版支持扫描本地或已挂载的媒体目录，读取随片保存的 NFO、封面和字幕，按片名、编号和演员查找影片，编辑资料，管理收藏和片单，以及记录播放进度。

影院会员用于解锁在线资料与海报刮削、资料库同步及网盘批量任务。会员权益以小歆账号为准，Win、NAS、Android 和服务器版共用同一份有效期。目前标准版可下载，正式会员购买尚未开放。

Android 上显示的影片、收藏、片单和进度来自当前连接的影院实例。

## 详细使用说明

用示例片库演示从新建媒体库、导入目录，到搜索《海街来信》、播放和续看的完整流程。

![示例片库演示，从导入文件夹到搜索、播放和继续观看](docs/import-and-play.gif)

应用内有完整的分步操作手册。电脑端打开「设置 → 操作手册」，手机页面打开「我的 → 操作手册」。

### 1. 安装并登录

**Windows x64**

1. 下载并解压整个 ZIP，双击 `Xiaoxin.Media.exe`。
2. 如果启动时提示缺少 WebView2，先安装运行时再打开。 [Microsoft WebView2 下载页](https://developer.microsoft.com/en-us/microsoft-edge/webview2/)
3. 用已有的小歆账号登录。首次注册或找回密码可使用登录页入口。

**NAS x64（Docker Compose）**

1. 在支持 Docker Compose 的 x86-64 NAS 上解压安装包，进入包含 `compose.yaml` 的目录。

   ```sh
   tar -xzf midnight-cinema-1.1.3-nas-x64.tar.gz
   cd midnight-cinema-1.1.3-nas-x64
   ```

2. 如果要用现有媒体目录，并让局域网内的电脑或手机连接，在同目录创建 `.env`。把示例路径和 IP 改成这台 NAS 的实际值。

   ```dotenv
   CINEMA_MEDIA_PATH=/volume1/video
   CINEMA_BIND_HOST=192.168.1.10
   CINEMA_PORT=18080
   ```

   如果使用安装目录里的 `media/`，可省略 `CINEMA_MEDIA_PATH`，然后运行 `mkdir -p media`。容器以只读方式访问媒体目录，需要 NAS 上的容器用户（UID 1654）有权读取文件并进入各级子目录。

3. 执行以下命令启动。首次构建需要下载基础镜像和 FFmpeg。

   ```sh
   docker compose up -d --build
   docker compose ps
   ```

4. 在浏览器打开配置的地址，例如 `http://192.168.1.10:18080`，用小歆账号登录。默认只在 NAS 本机监听 `http://127.0.0.1:18080`。导入时选择容器内的 `/media` 或其子目录。

**Linux x64 服务器**

1. 在 Ubuntu 24.04 x86-64 上，用普通用户解压并启动。

   ```sh
   tar -xzf midnight-cinema-1.1.3-linux-x64.tar.gz
   cd midnight-cinema-1.1.3-linux-x64
   ./start.sh
   ```

2. 默认从服务器本机打开 `http://127.0.0.1:18080`。需要局域网设备访问时，把 `192.168.1.10` 改成服务器的局域网 IP，再用 `ASPNETCORE_URLS=http://192.168.1.10:18080 ./start.sh` 启动。
3. 登录后扫描默认的 `media/`，或启动前将 `CINEMA_MEDIA_ROOT` 设为服务可读的绝对路径。需要兼容转码时，通过系统软件源安装 FFmpeg，并确认 `ffmpeg` 和 `ffprobe` 可从 PATH 调用。

**Android**

1. 在 Android 8.0 或以上设备安装 APK，让手机连到能够访问 NAS 或服务器的网络。
2. 打开应用，输入部署后可访问的完整影院地址，例如 `http://192.168.1.10:18080`。连接后用小歆账号登录。也可以用手机浏览器打开同一地址。

### 2. 新建媒体库并导入视频

1. 打开「设置 → 媒体库管理 → 新建媒体库」。按内容选择「电影」「电视节目」等类型，再填一个库名，例如「周末剧场」。
2. 点「添加文件夹」。Windows 选本机可读目录，NAS 的 Docker 版选 `/media` 或其子目录，Linux 选服务可访问的媒体目录。选好后点「添加该文件夹」。
3. 点「确认创建」开始扫描。完成后回到「影片库」，点刚建好的分类，打开一部影片核对「播放来源」。
4. 日后增加或移动文件时，回到「媒体库管理」，打开该媒体库并对相应文件夹点「重新扫描」。「解除关联」会移除片库对该目录的引用，原始文件保留在原目录。

可以把资料、封面和外挂字幕与视频放在同一目录。示例视频是 `海街来信.mp4`，对应的文件可以命名为 `海街来信.nfo`、`海街来信-poster.jpg` 和 `海街来信.zh.srt`。放好后重新扫描。NAS 版对已从文件名识别编号的影片可能跳过 NFO 读取，需要调整的资料可在影片详情里手动编辑。

### 3. 搜索、播放和整理

- **搜索与筛选**。在「影片库」按片名、编号或演员搜索。可先选媒体库分类，再用「筛选」缩小范围。手机页面可点右上角的搜索图标。
- **播放与字幕**。打开影片详情，在「播放来源」核对并选择文件，点「立即播放」。播放器的「字幕」菜单可切换已识别的字幕，也可加载本地 `.srt` 或 `.vtt`。
- **续播**。退出播放器后，到「继续观看」打开同一部影片，点「继续播放」。电脑和手机要接着同一进度，请访问同一个影院地址，并登录同一个小歆账号。
- **收藏与片单**。在影片详情点「想看」收藏，或用「加入片单」创建及选用片单。可从「我的收藏」「我的片单」找回。
- **修改影片信息**。从详情页的更多操作进入「编辑资料」，核对片名、演员、简介等字段后保存。

### 4. 网盘、资料同步与会员入口

- **挂载网盘文件夹**。已有挂载目录可以在「媒体库管理」中添加和扫描。应用内授权可从「设置 → 网盘连接」进入，Windows 对应入口叫「网盘授权」。按页面提示完成授权，再核对所选账号和文件夹。
- **在线资料和海报**。已有相应权益时，可从影片详情的「编辑资料」打开「自定义刮削」，用片名和年份搜索，核对候选资料后保存。只想换图可选「更换海报」。
- **同步与任务**。在「设置」查看可用的资料库同步入口和进度。可用的网盘下载入口在影片详情，任务提交后可在「下载任务」查看状态。归档后回「播放来源」核对文件。
- **查看会员状态**。电脑端点账号头像进入「会员中心」，手机端从「我的」进入。可在会员中心查权益、有效期和可用的试用或兑换入口。

### 常见问题

| 遇到的问题 | 怎么处理 |
| --- | --- |
| 手机连不上影院 | 确认手机能访问影院所在网络，地址填写的是 NAS 或服务器的 IP 和端口。NAS 上运行 `docker compose ps` 检查服务，再核对 `.env` 的监听地址。 |
| 扫描以后片库为空 | 检查媒体库关联的目录、容器的 `/media` 挂载和读取权限。回到「影片库」清空筛选，选中刚建的分类，必要时重新扫描。 |
| 有条目但打不开视频 | 在「播放来源」确认文件仍可访问。可尝试另一版本，或在播放器提供时使用「兼容转码」。Windows 上也可按下载区的说明配置 libmpv。 |
| 找不到字幕 | 检查字幕和视频是否同目录、主文件名是否一致，重新扫描。也可以从播放器的「字幕」菜单加载本地字幕。 |
| 手机和电脑的收藏或进度对不上 | 核对两边是否连接同一个影院地址并用同一个小歆账号登录。 |
| 升级 NAS 或服务器时怎么保留数据 | NAS 版沿用原 `.env` 和 `cinema-data` 数据卷。Linux 服务器版保留原 `CINEMA_DATA_ROOT`（默认是安装目录下的 `data/`），停止旧进程后再启动新版。 |
