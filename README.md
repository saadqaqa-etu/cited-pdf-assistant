# Cited PDF Assistant

Ask questions about a PDF and get answers with clickable page citations, a small retrieval-augmented generation (RAG) demo that runs entirely in the browser.

**Live demo:** https://saadqaqa-etu.github.io/cited-pdf-assistant/

## What it does

1. **Parse**: reads the PDF in the browser with pdf.js (nothing is uploaded).
2. **Chunk**: splits each page into page-tagged chunks of about 650 characters, on sentence boundaries.
3. **Retrieve**: ranks chunks with a hand-written BM25 scorer (k1 = 1.5, b = 0.75) plus a light stemmer.
4. **Generate**: when an LLM is available, it answers from the top 5 passages only and cites a page after every claim. If the answer isn't in the sources, it says so.
5. **Cite**: page citations are clickable and jump to the passage they came from.

If no LLM is available, it falls back to an extractive answer. It quotes the best-matching sentences, but only when a distinctive query term actually appears in the document. Otherwise it answers "The document doesn't cover this."

A fictional sample document (a bike shop's customer service handbook) is built in so you can try it right away, including a question it should refuse.

## Run locally

It's a single static file, so you can open `index.html` in a browser or serve the folder:

```bash
python -m http.server 8000
```

## Production notes

For a real deployment I'd swap BM25 for hybrid search: multilingual embeddings in pgvector or Qdrant, plus BM25 and a cross-encoder reranker. I'd also add an evaluation set to track answer faithfulness and citation accuracy.

## Stack

Vanilla JavaScript · pdf.js · BM25 · LLM generation with grounded citations

---

Built by [Saad Qaqa](https://github.com/saadqaqa-etu), AI/ML engineer (NLP, RAG, LLM agents).
