An advanced Agentic Retrieval-Augmented Generation (RAG) system designed for the medical domain.
This chatbot integrates domain-specific datasets, FAISS vector search, and Large Language Models (LLMs) with multi-agent orchestration to provide safe, accurate, and clinically reliable answers.

**Architecture Overview**

**1. Data Ingestion & Indexing**
Sources: MedQuAD CSVs, Synthea patient records, medical books/PDFs
Preprocessing & embeddings for semantic search
FAISS index built and persisted for efficient retrieval

**2. Query Handling**
User query passed through an LLM Router
Query Expansion (HyDE) ensures better contextual retrieval

**3. Retrieval & Reranking**
Retrieve top matches from FAISS
LLM-based reranking ensures the most relevant context is prioritized

**4. Agent Layer & Evaluation**
Retriever Agent → Multi-source retrieval
Synthesizer Agent → Per-source answer generation
Judge Agent → Evaluates faithfulness & relevance
Confidence Scorer → Combines metrics and decides if answer is safe
If confidence is low → The system refines and retries until a reliable answer is produced

**5. Evaluation Metrics & LLM Selection**
Metrics: Faithfulness, Relevance, Confidence, Accuracy, Token usage, Cost, Human review
LLM Priority Order:
Gemini (Google)
OpenAI GPT
Grok (xAI)

DeepSeek
