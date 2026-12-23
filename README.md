# 午夜私映

午夜私映是一款可自托管的成人向视频管理软件。用小歆账号登录后，可以导入自己的媒体目录，在片库里浏览、整理和播放视频。首次启动时片库为空。

## 下载

在 [GitHub Releases](https://github.com/jinwei5802-arch/midnight-cinema/releases/latest) 选择对应平台。用同一页的 `SHA256SUMS.txt` 核对下载文件。

| 版本 | 使用方式 |
| --- | --- |
| Windows x64 | 解压后运行 `Xiaoxin.Media.exe`，需要 Microsoft Edge WebView2 Runtime。 |
| NAS x64 | 用包内的 Docker Compose 启动，在浏览器打开自己的 NAS 影院地址。 |
| Android | Android 8.0 及以上。安装 APK 后填写已部署的影院地址。 |
| Linux x64 服务器 | 解压后运行 `./start.sh`，默认在本机 18080 端口提供服务。 |

Windows 遇到片源编码不受 WebView2 支持时，可以从 [mpv 官方发布页](https://github.com/mpv-player/mpv/releases/tag/v0.42.0) 下载 Windows x64 LGPL 版 libmpv，把 `libmpv-2.dll` 放在程序旁边。

## 标准版与会员

标准版支持扫描本地或已挂载的媒体目录，读取随片保存的 NFO、封面和字幕，按片名、编号和演员查找影片，编辑资料，管理收藏和片单，以及记录播放进度。

影院会员用于解锁在线资料与海报刮削、资料库同步及网盘批量任务。会员权益以小歆账号为准，Win、NAS、Android 和服务器版共用同一份有效期。目前标准版可下载，正式会员购买尚未开放。

Android 上显示的影片、收藏、片单和进度来自当前连接的影院实例。
