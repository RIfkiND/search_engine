# 🔎 Go Search Engine

A **high-performance experimental search engine** built with **Golang** and **Next.js**, implementing classical information retrieval algorithms like **TF-IDF** and **BM25**.

It combines **local indexing**, **live API search**, and **web crawling** to deliver fast and relevant search results from multiple developer knowledge sources.

---

# ✨ Features

- ⚡ **BM25 Ranking** for high-quality relevance scoring  
- 📊 **TF-IDF indexing** for efficient document retrieval  
- 🌐 **Multi-source search**
  - Wikipedia
  - Dev.to
  - Hacker News
- 🔄 **Hybrid search strategy**
  - Local index
  - Live APIs
  - Background crawling
- 🤖 **Auto-crawling** when local results are insufficient
- 💡 **Autocomplete suggestions**
- 🔥 **Popular search tracking**
- 📈 **Debug metrics for index analysis**
- 🧠 Built with **Golang backend + Next.js frontend**

---

# 🏗 Architecture

```
User
 │
 ▼
Next.js Frontend
 │
 ▼
Golang API Server
 │
 ├── BM25 / TF-IDF Search Engine
 ├── Local Document Index
 ├── Crawlers
 │     ├── Wikipedia API
 │     ├── Dev.to API
 │     └── HackerNews API
 │
 └── Search Strategies
       ├── Local
       ├── Live
       ├── Hybrid
       └── Smart
```

---

# 🚀 Tech Stack

### Backend
- Golang
- Custom BM25 implementation
- TF-IDF indexing
- Concurrent crawlers

### Frontend
- Next.js
- Modern search UI
- Real-time query suggestions

---

# 🔎 API Documentation

Base URL

```
http://localhost:8080
```

---

# Search

### GET `/api/v1/search`

Main search endpoint.

<table>
<tr>
<th>Query Param</th>
<th>Values</th>
<th>Default</th>
<th>Notes</th>
</tr>

<tr>
<td>q</td>
<td>any string</td>
<td><b>required</b></td>
<td>search query</td>
</tr>

<tr>
<td>mode</td>
<td>smart / local / live / hybrid</td>
<td>smart</td>
<td>search strategy</td>
</tr>

<tr>
<td>source</td>
<td>wikipedia / devto / hackernews</td>
<td>all</td>
<td>filter by source</td>
</tr>

<tr>
<td>limit</td>
<td>1–100</td>
<td>10</td>
<td>max results</td>
</tr>

<tr>
<td>auto_crawl</td>
<td>true / false</td>
<td>true</td>
<td>auto-fetch if fewer than 3 results</td>
</tr>

<tr>
<td>autocomplete</td>
<td>true</td>
<td>—</td>
<td>returns term/title suggestions</td>
</tr>

<tr>
<td>popular</td>
<td>true</td>
<td>—</td>
<td>returns popular searches</td>
</tr>
</table>

---

# Search Modes

### smart

Default strategy.

1. Search **local BM25 index**
2. If fewer than **3 results**
3. Trigger **background crawl**
4. Fetch **live results immediately**

Best balance between **speed and freshness**.

---

### local

Uses **only the local BM25 index**.

Fastest option.

```
GET /api/v1/search?q=golang&mode=local
```

---

### live

Queries external APIs **in real time**.

Sources:
- Wikipedia
- Dev.to
- Hacker News

```
GET /api/v1/search?q=golang&mode=live
```

---

### hybrid

Runs **local search + live APIs simultaneously**, then merges results.

```
GET /api/v1/search?q=machine+learning&mode=hybrid&limit=20
```

---

# Example Queries

```
GET /api/v1/search?q=golang
GET /api/v1/search?q=machine+learning&mode=hybrid&limit=20
GET /api/v1/search?q=golang&mode=live&source=devto
GET /api/v1/search?q=go&autocomplete=true&limit=8
GET /api/v1/search?q=anything&popular=true
```

---

# 🕷 Crawling API

### POST `/api/v1/crawl`

Fetch and index documents from external sources.

---

## Wikipedia

<table>
<tr>
<th>Type</th>
<th>Description</th>
</tr>

<tr>
<td>search</td>
<td>Search Wikipedia</td>
</tr>

<tr>
<td>random</td>
<td>Random articles</td>
</tr>

<tr>
<td>title</td>
<td>Fetch a specific article by title</td>
</tr>
</table>

Examples

```
POST /api/v1/crawl?source=wikipedia&type=search&q=golang&limit=10
POST /api/v1/crawl?source=wikipedia&type=random&count=5
POST /api/v1/crawl?source=wikipedia&type=title&title=Go+programming
```

---

## Dev.to

<table>
<tr>
<th>Type</th>
<th>Description</th>
</tr>

<tr>
<td>search</td>
<td>Search articles</td>
</tr>

<tr>
<td>latest</td>
<td>Fetch latest articles</td>
</tr>
</table>

Examples

```
POST /api/v1/crawl?source=devto&type=search&q=golang&limit=10
POST /api/v1/crawl?source=devto&type=latest&limit=20
```

---

## Hacker News

<table>
<tr>
<th>Type</th>
<th>Description</th>
</tr>

<tr>
<td>search</td>
<td>Search posts</td>
</tr>

<tr>
<td>top</td>
<td>Fetch top posts</td>
</tr>
</table>

Examples

```
POST /api/v1/crawl?source=hackernews&type=search&q=golang&limit=10
POST /api/v1/crawl?source=hackernews&type=top&limit=20
```

---

# 🛠 Debug & Health

### Debug

```
GET /api/v1/debug
```

Returns

- total indexed documents
- average document length
- index size
- recently crawled docs

---

### Health Check

```
GET /health
```

Used for **liveness checks and monitoring**.

---

# 🧠 Search Algorithms

## TF-IDF

Measures the importance of a term in a document relative to the entire corpus.

```
TF-IDF = TF(term, doc) * IDF(term)
```

---

## BM25

BM25 improves TF-IDF by considering:

- document length normalization
- term frequency saturation

```
score(D,Q) = Σ IDF(qi) * ((f(qi,D) * (k1 + 1)) /
                        (f(qi,D) + k1 * (1 - b + b * |D| / avgdl)))
```

---

# 🖥 Running the Project

### Backend

```
cd golang_search_engine
go run main.go
```

Server runs on

```
http://localhost:8080
```

---

### Frontend

```
cd frontend_search_engine
npm install
npm run dev
```

Open

```
http://localhost:3000
```

---

# 📜 License

MIT License

---

⭐ If you like the project, consider **starring the repo**.
