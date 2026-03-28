# Query Enhancement Techniques

This repository documents three key techniques for improving query effectiveness in information retrieval and retrieval‑augmented generation (RAG) pipelines: **Query Expansion**, **Query Decomposition**, and **HyDE (Hypothetical Document Embeddings)**.

---

## 📌 1. Query Expansion
Query Expansion reformulates a user’s query to improve recall and precision in search results.

### 🔹 Techniques
- **Synonym Expansion**: Add synonyms (e.g., `car` → `automobile`).
- **Semantic Expansion**: Use embeddings or knowledge graphs to include related concepts.
- **Spelling Correction**: Handle typos or variations.
- **Contextual Expansion**: Expand based on user intent or domain vocabulary.

### 🔹 Example
- Original Query: `AI security`
- Expanded Query: `AI security, machine learning safety, adversarial attacks, model robustness`

---

## 📌 2. Query Decomposition
Query Decomposition breaks down complex queries into smaller, manageable sub‑queries.

### 🔹 Techniques
- **Task Decomposition**: Split a query into subtasks.
- **Entity Decomposition**: Identify key entities and query them separately.
- **Temporal Decomposition**: Handle queries with time‑based components.

### 🔹 Example
- Original Query: `Impact of AI on healthcare and education in India`
- Decomposed Queries:
  1. `Impact of AI on healthcare in India`
  2. `Impact of AI on education in India`

---

## 📌 3. HyDE (Hypothetical Document Embeddings)
HyDE generates a **hypothetical answer/document** to the query, embeds it, and uses that embedding to retrieve relevant documents.

### 🔹 Workflow
1. **Generate Hypothetical Document**: A language model creates a plausible answer.
2. **Embed Hypothetical Document**: Convert the generated text into a vector embedding.
3. **Retrieve Similar Documents**: Use the embedding to find semantically similar documents in the vector store.

### 🔹 Example
- Query: `What are the effects of climate change on agriculture?`
- Hypothetical Document: *"Climate change affects agriculture through rising temperatures, altered rainfall patterns, and increased pest prevalence."*
- Embedding: Vector representation of the hypothetical document.
- Retrieval: Finds documents discussing temperature shifts, rainfall changes, and pest impacts.

---

## 📌 Comparison Table

| Technique            | Purpose                                | Strengths                                    | Limitations |
|----------------------|----------------------------------------|----------------------------------------------|-------------|
| Query Expansion      | Add related terms to improve recall    | Increases coverage, handles synonyms          | Risk of noise if expansion is too broad |
| Query Decomposition | Break complex queries into sub‑queries | Improves precision, handles multi‑faceted Qs | Requires recombination of results |
| HyDE                | Generate hypothetical doc for retrieval| Boosts semantic relevance, handles vague Qs  | Dependent on quality of generated doc |

---

## 📌 Use Cases
- **Search Engines**: Improve query understanding and retrieval.
- **RAG Pipelines**: Enhance context retrieval for LLMs.
- **Academic Research**: Handle complex, multi‑part queries.
- **Enterprise Knowledge Systems**: Improve document discovery.

---

## 📌 Conclusion
Query Expansion, Query Decomposition, and HyDE are complementary techniques that enhance query effectiveness. Together, they enable more accurate, context‑aware, and user‑friendly retrieval systems.
