# 🎬 Qdrant Vector Database – Movie Semantic Search (Lecture 8)

## 📌 Overview

This project demonstrates how to use **Qdrant Vector Database** to build a semantic movie search system.
Instead of traditional keyword search, this system uses **embeddings (vector representations)** to understand the *meaning* of a query and return the most relevant results.

---

## 🚀 Features

* ✅ Store movie data as vectors (embeddings)
* ✅ Attach metadata (payload) like title, genre, year
* ✅ Perform **semantic search** (meaning-based)
* ✅ Apply **filters** (genre, year)
* ✅ Create payload indexes for fast filtering
* ✅ Update or insert data using **upsert**
* ✅ Retrieve, scroll, and delete points from Qdrant

---

## 🧠 Key Concepts

### 🔹 Vector (Embedding)

Numerical representation of text used for similarity search.

### 🔹 Payload (Metadata)

Extra information stored with vectors:

```json
{
  "title": "Inception",
  "genre": "scifi",
  "year": 2010
}
```

### 🔹 Point

A single record in Qdrant:

```
Point = Vector + Payload + ID
```

---

## ⚙️ Setup

### 1. Install Dependencies

```bash
pip install qdrant-client sentence-transformers
```

---

### 2. Initialize Qdrant Client

```python
from qdrant_client import QdrantClient

client = QdrantClient(
    url="YOUR_QDRANT_URL",
    api_key="YOUR_API_KEY"
)
```

---

## 📥 Data Insertion (Upsert)

```python
client.upsert(
    collection_name="movies",
    points=points
)
```

👉 Upsert = Insert + Update (safe operation)

---

## 🔍 Semantic Search (Without Filter)

```python
results = client.query_points(
    collection_name="movies",
    query=query_embedding,
    limit=3
)

for r in results.points:
    print(r.payload["title"], r.score)
```

---

## 🎯 Search with Filters

```python
from qdrant_client.models import Filter, FieldCondition, MatchValue, Range

search_filter = Filter(
    must=[
        FieldCondition(
            key="genre",
            match=MatchValue(value="scifi")
        ),
        FieldCondition(
            key="year",
            range=Range(gte=2000, lte=2010)
        )
    ]
)
```

---

## 📊 Payload Indexing (Important)

```python
client.create_payload_index(
    collection_name="movies",
    field_name="genre",
    field_schema="keyword"
)

client.create_payload_index(
    collection_name="movies",
    field_name="year",
    field_schema="integer"
)
```

👉 Required for filtering in Qdrant Cloud

---

## 🔄 Scroll Data

```python
points, _ = client.scroll(
    collection_name="movies",
    limit=10
)
```

---

## ❌ Delete Points

```python
client.delete(
    collection_name="movies",
    points_selector=[9, 10]
)
```

---

## 🧹 Data Normalization

```python
def normalize(text):
    return text.lower().replace("-", "").replace("_", "").strip()
```

👉 Ensures consistent filtering (e.g., "Sci-Fi" → "scifi")

---

## 🧪 Example Query

```text
"sci-fi movies about space exploration"
```

👉 Returns semantically similar movies based on meaning

---

## 🧠 Learnings from This Lecture

* Difference between **vector search** and **keyword search**
* Importance of **payload indexing**
* How **filters + embeddings** work together
* Handling real-world issues like normalization & mismatches
* Understanding Qdrant APIs (`upsert`, `query_points`, `scroll`, `delete`)

---

## 📌 Conclusion

This project shows how modern AI-powered search works using vector databases like Qdrant.
It is a foundational step toward building **RAG systems, recommendation engines, and AI assistants**.

---

## 👨‍💻 Author

**DS**
AI Developer | Python | LLM Applications | Vector Databases

---

## ⭐ Support

If you found this helpful, consider giving this repo a ⭐ on GitHub!
