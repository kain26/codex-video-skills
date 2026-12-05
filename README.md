# Codex 视频制作技能

- [explainer-video](explainer-video/SKILL.md) 把脚本、分镜、配音和字幕合成为讲解视频，另行导出封面。
- [video-voiceover](video-voiceover/SKILL.md) 用 `edge-tts` 生成旁白和带时间码的字幕，也可以单独生成 MP3。

将两个技能目录一起复制到 Codex 的用户技能目录（默认 `~/.codex/skills/`）。在 Codex 里输入「用 `$explainer-video` 做一支 60 秒的讲解视频」或「用 `$video-voiceover` 给这段文字生成中文旁白」。

通过 `edge-tts` 合成语音需要联网。使用 FFmpeg 渲染时，环境还需提供 FFmpeg 或 `imageio-ffmpeg`。
