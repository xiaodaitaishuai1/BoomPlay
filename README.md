# BoomPlay

BoomPlay 是一款使用 Boomplay 音乐目录的原生 Android 播放器。可以从首页挑选专辑和歌单，也可以搜索单曲，把喜欢的歌加入队列，在后台继续听。

<p>
  <img src="screenshot-home.png" alt="BoomPlay 首页" width="200">
  <img src="screenshot-player.png" alt="BoomPlay 播放器" width="200">
  <img src="screenshot-library.png" alt="BoomPlay 音乐库" width="200">
</p>

## 播放体验

- **跟着歌词听歌**。在播放页切换封面和歌词，逐句高亮，点某一行可以跳到对应时间。
- **把队列存成歌单**。拖动调整歌曲顺序、移除单曲，再把整组歌曲保存为本地歌单。
- **睡前继续听**。设置定时关闭，或选择在当前歌曲结束后停止。后台播放支持系统媒体控件。

## 本地运行

使用 JDK 21 和 Android SDK Platform 36。在仓库根目录将 `app-config.gradle.example` 复制为 `app-config.gradle`，填入本机签名文件的路径和凭据。Debug 和 Release 共用这份签名配置。完成后在 Android Studio 运行 `app`，或使用下方的 Gradle 命令。

在 Windows PowerShell 中运行：

```powershell
.\gradlew.bat assembleDebug
.\gradlew.bat testDebugUnitTest lintDebug
.\gradlew.bat connectedDebugAndroidTest
```

调试 APK 位于 `app/build/outputs/apk/debug/app-debug.apk`。首次同步时可通过 `ANDROID_HOME` 或本机 `local.properties` 的 `sdk.dir` 指定 SDK。已有安装需要使用原签名密钥才能覆盖更新。

## 曲库与播放设置

- 从首页进入艺人、专辑或歌单详情，也可以按歌曲名分页搜索。本地音乐库使用 Room 保存收藏、歌单、最近播放和搜索记录。
- 迷你播放器和完整播放器共享队列，支持拖动进度、随机播放和循环播放。重启后会恢复队列与上次的位置，等待手动播放。
- 队列可以清空，保存为歌单时会自动去重。播放页提供 15、30、60 分钟或自定义时长的睡眠定时器。
- 音质可以自动或手动选择，变更后在下次选取播放源或手动重试时生效。音源恢复会限制重试次数，失败后保留当前歌曲。
- 地区偏好支持中国大陆（默认）、中国香港和中国台湾。应用记录所选地区，用于首页和合集详情请求，实际返回内容也取决于上游服务。
- 歌词来自 Boomplay 的只读接口。缺少歌词时会显示“No lyrics”，音频可以继续播放。

## 开发与资源

音频播放使用 AndroidX Media3。设备测试 `LiveMusicFlowTest` 会访问实际的后端和 CDN，并将 `boomplay-` 前缀的截图保存到设备的 Download 目录。其余测试使用本地样例或隔离数据库。

目录与音频请求遵循服务的地区和账号访问限制。此版本聚焦音乐浏览与在线播放，免登录使用，无广告或遥测。API 参考和本地验证记录保存在未纳入版本控制的 `docs/` 目录。

界面沿用 Audiory B 风格，部分控制图标改编自 Audiory 项目。应用标志、循环图标和箭头在本项目绘制，分发前请核对素材授权。
