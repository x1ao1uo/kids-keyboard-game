# Usage

## Prerequisites

- 现代浏览器(Chrome / Edge 推荐,支持 Keyboard Lock API)。
- 中文音频素材:由 `scripts/gen_tts.py` 用 `edge-tts` + 微软云希
  `zh-CN-XiaoxiaoNeural` 预生成,落 `tts/`。

## Run

```bash
# 方式一:Chrome 全屏/无痕启动,直开页面
google-chrome --kiosk index.html
# 方式二:本地 HTTP 服务
python3 -m http.server 8080
# 浏览器访问 http://localhost:8080/index.html 或 /arrows.html
```

## Regenerate assets

```bash
python3 -m venv /tmp/tts-venv && /tmp/tts-venv/bin/pip install edge-tts
/tmp/tts-venv/bin/python scripts/gen_tts.py
python3 scripts/download_fruits_3d.py   # 需联网,从 microsoft/fluentui-emoji 下载
```