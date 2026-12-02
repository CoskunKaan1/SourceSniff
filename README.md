# SourceSniff 🔍

> **A blazing-fast, locally hosted code search engine powered by an Inverted Index architecture.**

SourceSniff is a lightweight, self-hosted code search engine designed to index and search local codebases in milliseconds. Built with **Python (FastAPI)** and a **Vanilla JS + Tailwind CSS** dark-mode interface, it keeps all indexing and searching completely local.

![SourceSniff UI Preview](https://github.com/user-attachments/assets/4bdb9c47-e184-4963-9329-ecdd52ad0506)

## Key Features

- **Inverted Index Search (`core/indexer.py`, `core/parser.py`)**: Scans directories, strips punctuation/operators, tokenizes lines into lowercase keywords, and maps words to `{path, lines, preview}` entries stored in `data/index.json`.
- **FastAPI REST Backend (`backend/`)**: Asynchronous scanning via FastAPI `BackgroundTasks`, mtime-cached index lookups, and auto-generated Swagger (`/docs`) & ReDoc (`/redoc`) documentation.
- **Incremental File Watcher (`core/watcher.py`)**: Standalone `watchdog`-based CLI watcher that detects file edits, creations, and deletions and updates `data/index.json` incrementally with debounced saves.
- **Dark-Mode Web UI (`frontend/`)**: Glassmorphism single-page interface with 400ms debounced live search, matched file list, and **Highlight.js** syntax-highlighted code previews.
- **Configurable Filtering (`config.json`)**: Customize `supported_extensions`, `max_file_size_kb`, and `ignore_list` (`.git`, `node_modules`, `__pycache__`, etc.).

## Tech Stack

- **Backend**: Python 3.11+, FastAPI, Uvicorn, Pydantic, Watchdog
- **Frontend**: HTML5, Vanilla JavaScript, Tailwind CSS, Highlight.js
- **Storage**: Local JSON Inverted Index (`SourceSniff/data/index.json`)

## Project Structure

```text
SourceSniff/
├── README.md
└── SourceSniff/
    ├── config.json
    ├── requirements.txt
    ├── backend/
    │   ├── main.py
    │   ├── models/schemas.py
    │   └── routes/search.py
    ├── core/
    │   ├── indexer.py
    │   ├── parser.py
    │   └── watcher.py
    ├── data/
    │   └── index.json
    └── frontend/
        ├── index.html
        ├── css/style.css
        └── js/app.js
```

## Getting Started

### Prerequisites

- Python 3.11+

### Installation & Run

```bash
git clone https://github.com/CoskunKaan1/SourceSniff.git
cd SourceSniff/SourceSniff

python -m venv venv
# Windows
venv\Scripts\activate
# macOS / Linux
source venv/bin/activate

pip install -r requirements.txt
python -m uvicorn backend.main:app --port 8000
```

Open your browser at `http://localhost:8000` (API documentation at `http://localhost:8000/docs`).

### Optional: Live File Watcher

To automatically keep the index in sync while editing code, run the standalone watcher in a second terminal from `SourceSniff/SourceSniff`:

```bash
python -m core.watcher /path/to/your/project
```

## API Endpoints

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/api/scan` | Start background indexing for a local directory path |
| `GET` | `/api/search?q=<query>` | Search the inverted index (case-insensitive) |
| `GET` | `/api/status` | Check indexing status, indexed path, and unique word count |
| `GET` | `/api/health` | Service health check |
