# Crawrix

Crawrix is a full-stack web application that scans a search query and links to relevant websites, handling each keyword separately.

- **Frontend:** React + TypeScript, built with Vite
- **Backend:** Python + Flask (async), httpx and BeautifulSoup
- **Code style:** ESLint and Prettier
- **Live demo:** https://crawrix-frontend.vercel.app/

The interface is responsive, mobile-friendly, uses a dark theme by default, and can be installed as a Progressive Web App.

> Detailed, versioned documentation lives in the repository: [`[docs/](https://github.com/babayaga0x/CRAWRIX-v4.0.0/tree/main/docs)`](https://github.com/babayaga0x/CRAWRIX-v4.0.0/tree/main/docs). This wiki is a short overview.

## Contents

- [Mission](#mission)
- [Quick start](#quick-start)
- [API](#api)
- [Usage example](#usage-example)
- [Backend requirements](#backend-requirements)
- [Updates](#updates)
- [License](#license)

## Mission

The goal of Crawrix is simple: help people find what they need here and now. It is useful for everyday users, SEO analysts and web developers.

**How is it different from a regular search engine?** A regular search engine struggles with a query made of several unrelated words. Crawrix searches each keyword on its own, collects results from several sources and groups them by category.

It is also not a professional SEO suite such as Moz or Semrush. Crawrix is aimed at a regular user who needs to find information quickly.

The project will keep developing, with new features added over time.

## Quick start

You need Python 3, Node.js (npm included) and Git.

### 1. Get the code

```bash
git clone https://github.com/babayaga0x/CRAWRIX-v4.0.0.git
cd CRAWRIX-v4.0.0
```

### 2. Run the backend

```bash
cd server
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
python app.py
```

The server runs at `http://127.0.0.1:5000`. Check it with `GET /ping` (returns `pong`).

### 3. Run the frontend

In a second terminal, from the repository root:

```bash
npm install
npm run dev
```

The frontend runs at `http://localhost:5173`.

> By default the frontend calls the **production** backend. To use your local one, change `API_URL` in `src/features/search/searchApi.ts`. See [[Installation](https://github.com/babayaga0x/CRAWRIX-v4.0.0/blob/main/docs/installation.md)](https://github.com/babayaga0x/CRAWRIX-v4.0.0/blob/main/docs/installation.md).

## API

The API takes a list of keywords and returns links for each of them. For every keyword it queries Bing, Yahoo, DuckDuckGo, Wikipedia, Reddit, Qwant and Stack Overflow, merges the results and assigns each link a category.

> **Note:** not intended for heavy production use. The API is limited to 10 requests per minute per IP, and changes on external sites may affect parsing.

### `POST /parse`

Request:

```json
{
  "keywords": ["python", "coffee"],
  "lang": "en"
}
```

- `keywords`: up to 10 strings, each up to 50 characters.
- `lang`: UI language (`en` or `es`). Sent by the frontend, currently not used by the backend.

Response:

```json
[
  {
    "keyword": "python",
    "links": [
      {
        "url": "https://www.python.org",
        "title": "Welcome to Python.org",
        "snippets": ["The official home of the Python Programming Language."],
        "sources": ["bing"],
        "type": "general"
      }
    ]
  }
]
```

`type` is one of `technical`, `discussion`, `knowledge`, `news`, `general`.

Status codes:

- `200 OK`: success
- `400 Bad Request`: invalid input
- `429 Too Many Requests`: rate limit exceeded

### `GET /ping`

Health check. Returns `pong`.

Full reference: [[API endpoints](https://github.com/babayaga0x/CRAWRIX-v4.0.0/blob/main/docs/api-endpoints.md)](https://github.com/babayaga0x/CRAWRIX-v4.0.0/blob/main/docs/api-endpoints.md).

## Usage example

```bash
curl -X POST http://127.0.0.1:5000/parse \
  -H "Content-Type: application/json" \
  -d '{"keywords": ["python", "coffee"], "lang": "en"}'
```

In the web interface, enter keywords separated by commas, for example `python, coffee, football`. See the [[usage guide](https://github.com/babayaga0x/CRAWRIX-v4.0.0/blob/main/docs/usage.md)](https://github.com/babayaga0x/CRAWRIX-v4.0.0/blob/main/docs/usage.md).

## Backend requirements

Main Python dependencies:

- Flask (with async support)
- Flask-Cors
- Flask-Limiter
- httpx
- Requests
- BeautifulSoup4

The full pinned list is in [`[server/requirements.txt](https://github.com/babayaga0x/CRAWRIX-v4.0.0/blob/main/server/requirements.txt)`](https://github.com/babayaga0x/CRAWRIX-v4.0.0/blob/main/server/requirements.txt).

## Updates

See the [[Changelog](https://github.com/babayaga0x/CRAWRIX-v4.0.0/blob/554037d87a4da522a4942c31a1399b4a7258e4da/CHANGELOG.md)](https://github.com/babayaga0x/CRAWRIX-v4.0.0/blob/554037d87a4da522a4942c31a1399b4a7258e4da/CHANGELOG.md).

## License

Apache 2.0 with the Commons Clause. Commercial use requires written permission from the author. See the `README.md` and `LICENSE` in the repository.

---

Author: Martin Daniels, 2025.