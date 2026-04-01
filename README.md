# YouTube Downloader UI

![alt text](image.png)

A local web UI for downloading YouTube videos. Paste a URL, pick a resolution, and download.

Built with [Flask](https://flask.palletsprojects.com/) and [yt-dlp](https://github.com/yt-dlp/yt-dlp).

## Install

```bash
uv pip install youtube-downloader-ui
```

## Usage

### Run directly (no install needed)

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
uvx youtube-downloader-ui
```

### Run after installing

```bash
youtube-downloader-ui
```

This starts a local server at `http://127.0.0.1:8008` and opens your browser automatically.

### Options

```
--port PORT          Port to serve on (default: 8008)
--output-dir DIR     Directory to save downloads (default: ~/Downloads/youtube-downloader-ui/)
--no-browser         Don't auto-open the browser
```

## How it works

1. Paste a YouTube URL into the input bar
2. Available resolutions and estimated file sizes are shown
3. Select a quality and click Download
4. Progress is displayed in real time
5. Downloaded files are saved to `~/Downloads/youtube-downloader-ui/`

## Requirements

- Python 3.10+
- ffmpeg is bundled automatically via `imageio-ffmpeg` — no manual install needed.

## Disclaimer

This tool is provided for **educational and personal use only**.

Downloading videos from YouTube may violate [YouTube's Terms of Service](https://www.youtube.com/static?template=terms), which prohibit downloading content unless a download button or link is provided by YouTube itself. It is your responsibility to ensure that your use of this tool complies with all applicable terms of service, copyright laws, and local regulations.

The authors of this project are not responsible for any misuse of this software. Do not use this tool to download copyrighted content without permission from the content owner.

## License

MIT
