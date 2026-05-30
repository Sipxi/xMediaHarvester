# MediaHarvester

A command-line tool for downloading media from websites, HLS streams, DASH manifests, and direct URLs.

![Python](https://img.shields.io/badge/python-3.11%2B-blue)
![License](https://img.shields.io/badge/license-GPL--3.0-blue)
![Status](https://img.shields.io/badge/status-early%20dev-orange)

---

## Features

- HLS (M3U8) stream downloading — master + media playlist support
- MPEG-DASH (MPD) manifest parsing and segment fetching
- Direct HTTP/HTTPS media file downloads
- Generic HTML scraper for `<video>`, `<source>`, and `og:video` tags
- Configurable via `.env` or CLI flags
- Clean progress output via [Rich](https://github.com/Textualize/rich)

---

## Requirements

- Python 3.11+
- [ffmpeg](https://ffmpeg.org/download.html) installed and on your `PATH`

---

## Installation

```bash
git clone https://github.com/your-username/mediaharvester
cd mediaharvester
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env
```

---

## Usage

```bash
# Download from a URL (auto-detects HLS / DASH / direct / site)
python main.py download "https://example.com/video"

# Show detected media info without downloading
python main.py info "https://example.com/video"

# Specify output file
python main.py download "https://example.com/video" -o ~/Videos/output.mp4

# Set max concurrent segment downloads
python main.py download "https://example.com/stream.m3u8" --concurrency 8
```

Run `python main.py --help` or `python main.py <command> --help` for full options.

---

## Configuration

Copy `.env.example` to `.env` and edit as needed:

```env
USER_AGENT=Mozilla/5.0 (compatible; MediaHarvester/0.1)
COOKIE_FILE=                  # path to a Netscape-format cookies.txt
OUTPUT_DIR=./downloads
CONCURRENCY=4
FFMPEG_PATH=ffmpeg            # or full path if not on PATH
```

All `.env` values can be overridden with CLI flags.

---

## Project Structure

```
mediaharvester/
│
├── main.py                   # Entry point — python main.py ...
├── requirements.txt          # Runtime dependencies
├── requirements-dev.txt      # Dev dependencies (pytest, ruff, mypy)
├── .env.example              # Environment variable template
├── .gitignore
├── LICENSE
├── README.md
│
└── mediaharvester/           # Main package
    ├── __init__.py           # Version string
    ├── cli.py                # Click CLI commands
    ├── config.py             # Settings from .env / CLI flags
    ├── exceptions.py         # HarvesterError, ExtractorError, ...
    │
    ├── core/
    │   ├── downloader.py     # Orchestrates resolve → extract → save
    │   ├── resolver.py       # Detects media type (HLS / DASH / direct)
    │   └── session.py        # httpx client, retries, user-agent
    │
    └── extractors/
        ├── __init__.py       # Extractor registry
        ├── base.py           # BaseExtractor ABC
        ├── hls.py            # HLS / M3U8 extractor
        ├── dash.py           # MPEG-DASH extractor
        ├── direct.py         # Plain HTTP file download
        └── generic.py        # HTML scraper fallback
```

---

## Development

```bash
pip install -r requirements-dev.txt

# Lint
ruff check .

# Type check
mypy mediaharvester/

# Run tests
pytest
```

---

## Roadmap

- [ ] HLS segment download + merge
- [ ] DASH segment download + merge
- [ ] ffmpeg post-processing (remux to mp4)
- [ ] Cookie/auth support
- [ ] Resume interrupted downloads
- [ ] Quality selection (best / worst / specific resolution)
- [ ] Batch download from a text file of URLs

---

## Contributing

Pull requests are welcome. Please open an issue first to discuss larger changes.

1. Fork the repo
2. Create a feature branch (`git checkout -b feature/hls-resume`)
3. Commit your changes
4. Open a pull request

---

## License

GPL-3.0 — see [LICENSE](LICENSE) for details.