---
name: video-voiceover
description: Generate spoken narration with the local edge-tts installation and sync it to video. Use when the user asks for voiceover, 配音, or 旁白, or when an agreed video script calls for narration. Also use for stand-alone narration MP3s.
---

# 视频旁白

1. 按场景拆分旁白，一段一条音轨，按播放顺序编号。保留用户给出的原稿。需要调整数字、英文缩写或专名的读法时，单独准备合成文本，保留用于字幕的原文。
2. 先用 `command -v edge-tts` 检查本机是否已安装并可从 PATH 调用。简体中文可从云希 `zh-CN-YunxiNeural`、语速 `+10%` 起步，按用户要求和视频节奏调整。将输出写到项目的素材目录，为不同片段指定不同文件名。
3. 语音由微软在线服务合成。若网络需要代理，通过 `--proxy` 为该命令指定可用的代理 URL。

```sh
edge-tts \
  --voice zh-CN-YunxiNeural --rate=+10% \
  --text "这是一段用于视频开场的中文旁白。" \
  --write-media v0.mp3
ffprobe -v error -show_entries format=duration v0.mp3
```

4. 用 `ffprobe` 或 macOS 的 `afinfo` 核实各文件为非空、可解析且时长大于零的 MP3。剪辑时以音频实测时长安排镜头和停顿。需要字幕时，可在合成时加 `--write-subtitles v0.srt`，也可用项目已有的字幕流程。按各片段在最终时间轴上的起点对齐字幕。
5. 如果任务包含成片，把旁白加到视频时间轴并导出视频，确认导出的文件含音轨。可试听时，检查发音、画面同步、音量和截断。若任务只要求音频，交付 MP3。
