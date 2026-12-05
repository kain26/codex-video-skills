---
name: explainer-video
description: Produce a finished explainer or recap video with a script, narration, timed captions, diagrams, and a standalone cover. Use when the user asks Codex to make a teaching video, technical walkthrough, or narrated recap, or to revise its length, cover, or branding.
---

# 讲解视频制作

## 脚本和分镜

- 以用户给的片长、画幅和语言为准。用户要求简洁时，每个镜头讲一个重点。约一分钟的短片直接进入例子。约五分钟的讲解用一个例子贯穿各章，以操作、反馈和验证推进内容。
- 先核对关键事实、公式和数值。技术原理优先参考官方文档、工程文章或相关源码。把教学场景、假设输入和实测结果标清楚。脚本按「镜头重点、画面内容、旁白」编排。
- 工作原理适合流程图和少量命令或差异示例。计算型题材用图表标出关键条件。画面上的字负责指示当前步骤，细节由旁白和字幕承担。

## 音频与时间轴

- 中文配音沿用 [video-voiceover](../video-voiceover/SKILL.md)。按镜头合成音频，保留原字幕写法。遇到专有名词、代码标识或数字时，可单独调整合成文本的读法。
- 用实际音频时长安排镜头。将每段字幕按片段在最终时间轴的起点重新对齐，连同片头、留白和停顿一起计算，检查行宽。片长偏差明显时先改脚本或删重复段落，再按需要微调语速。目标是播放到结尾仍能听清最后一句。
- 先看项目已有的剪辑与渲染工具。用代码制作流程图和字幕卡片时，可用 Pillow 渲染 PNG，再用 FFmpeg 合成。先检查本机 FFmpeg。缺失时可用隔离环境中的 `imageio-ffmpeg` 获取可执行文件。

## 封面和交付

- 导出独立 PNG 封面，画幅和成片一致。标题和核心例子占主位。用户提供品牌 Logo 时，使用原图，以小尺寸放在边角作为识别标记。需要时在片头复用封面布局。
- 用常见可播放的 MP4（H.264 + AAC）交付成片。改版时用清楚的版本文件名，避免交错旧版与新版。
- 对最终文件检查实际时长、分辨率和音轨，完整解码一次。查看封面以及片头、中段、结尾的代表画面，检查字幕、品牌大小和内容可读性。有条件时试听发音、音量与收尾。报告实际验证范围。
- 回复提供成片和封面链接、实际时长。若讲解依赖外部资料，附关键来源。
