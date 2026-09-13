# Architecture

零依赖纯前端:两个 HTML 入口 + 本地 emoji / TTS 素材 + Python 脚本
用于离线生成音频与下载 3D 资源。

## Modules

| Path | Role |
|---|---|
| `index.html` | 小小键盘乐园(2~5 岁):字母 / 方向键 / 空格 → 语音 + emoji 喷射 |
| `arrows.html` | 小动物乐园(0~3 岁):按方向键切换 81 张矢量 SVG,带中文音频 |
| `emojis/` | 81 张 Twemoji / Fluent Emoji 矢量 SVG(本地) |
| `tts/` | 预生成的中文 mp3 音频(本地,edge-tts 制作) |
| `imgs/` | 备用图片资源 |
| `scripts/gen_tts.py` | 调用 `edge-tts` 重新生成 TTS 音频 |
| `scripts/download_fruits_3d.py` | 从 microsoft/fluentui-emoji 下载水果 SVG |

构建产物无 — 项目仅静态文件 + Python 脚本。