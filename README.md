# 曲影 AI (SongVlog AI)

喂给它任何一首歌，根据 **lyric · mood · rhythm · vibe · flow · tempo** 等维度理解音乐，自动生成不限时长的 vlog 视频。

## 目标平台

| 平台 | 方式 | 命令 |
|------|------|------|
| 🍎 iOS | Capacitor → Xcode → IPA | `./build.sh` → `open ios/App/App.xcworkspace` |
| 🤖 Android | Capacitor → Gradle → APK | `./build.sh` → `cd android && ./gradlew assembleDebug` |
| ⌚ 手表 | 窄屏自适应 + 触屏 | 同 APK |
| 👓 智能眼镜 | 窄FOV + 语音控制 | 说「生成/导出/暂停/重播」 |
| 💍 智能戒指 | DeviceOrientation 倾角 | 左右倾斜→切换分镜，上下→播放/暂停 |
| 🦯 智能手杖 | DeviceMotion 加速度 | 敲击→播放/暂停，挥动→重新渲染 |
| 🌐 Web | Vite 开发服务器 | `npm run dev` 或 `./serve.sh` |

## 技术栈（v2 重构）

| 层级 | 技术 | 职责 |
|------|------|------|
| 构建 | **Vite + TypeScript** | 模块化、类型安全、Tree-shaking |
| 音频分析 | **Essentia.js** (MTG/UPF WASM) + 本地降级 | BeatTrackerMultiFeature · KeyExtractor · Danceability |
| 情绪理解 | 本地分类器 | mood / flow / vibe 多维标签 |
| 分镜规划 | `story/planner` + 可选 **OpenAI API** | 段落→场景→字幕/主题映射 |
| 视频渲染 | **Canvas 2D** 主题引擎 | 9 种视觉主题，节拍同步 |
| 视频编码 | **FFmpeg.wasm**（Web 离线加速） | 帧离线渲染 + H.264/AAC MP4，速度快于实时 |
| 移动降级 | **MediaRecorder** | Capacitor 移动端自动降级实时录制 |
| 原生包装 | **Capacitor 6** | iOS/Android APK/IPA |
