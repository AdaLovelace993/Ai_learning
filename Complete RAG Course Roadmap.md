Complete RAG Course Roadmap
## Module 0 — AI & NLP Prerequisites (1 Week)
Learn
* What is an LLM?
* Transformers
* Attention Mechanism
* Tokenization
* Context Window
* Prompt Engineering
* Hallucinations

# Required Topics
 
* Encoder vs Decoder
* BERT
* GPT
* Embeddings
* Similarity Search
* Resources
* OpenAI Cookbook
* Hugging Face Course


## Module 1 — Information Retrieval (IR)

This is the foundation of RAG.

Learn
* Search Engines
* Inverted Index
* TF-IDF
* BM25
* Dense Retrieval
* Sparse Retrieval
* Hybrid Retrieval
* Concepts
* Precision
* Recall
* F1 Score
* MAP
* MRR
* nDCG
* Implement

-> Build a mini search engine.

Resources
Stanford IR Book


## Module 2 — Embeddings
Learn
* Sentence Embeddings
* Word Embeddings
* OpenAI Embeddings
* BGE
* E5
* MiniLM
* Cohere Embeddings
* Understand
* Cosine Similarity
* Euclidean Distance
* Dot Product
* Practice

Generate embeddings and compare semantic similarity.

Resources
Sentence Transformers Documentation

## Module 3 — Vector Databases
Learn
* Vector Search
* ANN Search
* HNSW
* IVF
* PQ
* Databases
* Chroma
* FAISS
* Pinecone
* Weaviate
* Qdrant
* Milvus
* Practice

Store and retrieve embeddings.

Resources
FAISS Documentation
Qdrant Documentation

## Module 4 — Building Basic RAG

Understand the full pipeline:

Documents
      ↓
Chunking
      ↓
Embedding
      ↓
Vector Database
      ↓
Retriever
      ↓
Prompt
      ↓
LLM
      ↓
Answer

Learn

Chunking
Indexing
Retrieval
Prompt Construction
Response Generation

Build your first PDF chatbot.

Resources
LlamaIndex Documentation
LangChain Documentation

RAG combines indexing, retrieval, and LLM generation to answer questions using external knowledge rather than relying only on the model's training data.

## Module 5 — Advanced Retrieval

* Query Rewriting
* Query Expansion
* Multi Query Retrieval
* Parent Document Retrieval
* Recursive Retrieval
* Metadata Filtering
* Retrieval Techniques
* HyDE
* Self Query Retriever
* Contextual Compression
* Auto Merging Retriever


## Module 6 — Reranking
Learn

Why top-k retrieval is not enough.

Study:

* Cross Encoder
* BGE Reranker
* Cohere Rerank
* Jina Reranker


## Module 7 — Advanced RAG Architectures

Study

* Naive RAG
* Corrective RAG (CRAG)
* Self RAG
* Adaptive RAG
* Graph RAG
* Agentic RAG
* Multi-Hop RAG
* Modular RAG
* Fusion RAG
* Recursive RAG
* Multimodal RAG

Also learn when each architecture is appropriate for different workloads. Research toolkits like RAGLAB and FlashRAG provide implementations and benchmarks for many advanced approaches.

## Module 8 — Evaluation

One of the most overlooked topics.

Learn

* Faithfulness
* Groundedness
* Answer Relevance
* Context Recall
* Context Precision
* Hallucination Detection

Frameworks

Ragas
DeepEval
TruLens
LangSmith

## Module 9 — Production RAG
Learn

* Caching
* Streaming
* Latency
* Scaling
* Monitoring
* Observability
* Guardrails
* Access Control
* Security
* PII Detection
* Cost Optimization
* Prompt Injection Defense
* Enterprise RAG systems require careful engineering around freshness, testing, security, and latency—not just retrieval quality.

## Module 10 — Frameworks

Learn each of these well.

* LangChain
* LangGraph
* LlamaIndex
* Haystack
* DSPy
* Semantic Kernel

Community discussions increasingly recommend choosing frameworks based on your use case rather than assuming one is universally better.

## Module 11 — Projects

Build progressively:

* PDF Chatbot
* Resume Assistant
* Company Knowledge Base
* Legal Document QA
* Medical Assistant
* Research Paper Search
* Codebase Assistant
* Financial Report Analyzer
* YouTube Video QA
* Multimodal RAG
* GraphRAG Knowledge Assistant
* Enterprise RAG with Authentication


## Module 12 — Research Papers

Read these foundational papers and reports:

* Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks (original RAG paper)
* Self-RAG
* Corrective RAG (CRAG)
* GraphRAG
* RAPTOR
* HyDE
* FlashRAG
* RAGLAB
* Best Documentation
* OpenAI Cookbook
* LangChain Docs
* LlamaIndex Docs
* Hugging Face Learn
* Sentence Transformers
* Qdrant Docs
* FAISS Documentation
* Free Courses
* DeepLearning.AI Courses
* freeCodeCamp YouTube
* IBM SkillsBuild
* Class Central RAG Course List (curated list of free and paid RAG courses)
* GitHub Repositories
* Awesome RAG Repository
* LangChain GitHub
* LlamaIndex GitHub
* Haystack GitHub
* DSPy GitHub

## The Awesome RAG repository is a valuable catalog of frameworks, papers, benchmarks, vector databases, and evaluation tools for deeper exploration.

Suggested learning order

* LLM fundamentals
* Information Retrieval
* Embeddings
* Vector Databases
* Basic RAG
* Advanced Retrieval
* Reranking
* Evaluation
* Production RAG
* Advanced RAG architectures
* End-to-end projects
* Research papers

Following this sequence will give you both the theoretical background and the engineering skills needed to build production-quality RAG systems.












Phase 1: Prerequisites (1–2 weeks)
Python

Learn:

Variables, loops, functions
OOP basics
File handling
Virtual environments
pip

Practice:

Build small Python projects
Use Jupyter Notebook

Resources:

Python documentation
Harvard CS50 Python
freeCodeCamp Python
SQL

Learn:

SELECT
JOIN
GROUP BY
Indexes
Basic optimization

Practice:

LeetCode SQL problems
Git & GitHub

Learn:

clone
commit
branch
merge
pull request
Phase 2: Machine Learning Foundations (2 weeks)

Learn:

Supervised learning
Unsupervised learning
Train/test split
Overfitting
Evaluation metrics

Libraries:

NumPy
Pandas
Matplotlib
Scikit-learn

Mini Projects:

Spam classifier
House price prediction
Sentiment analysis
Phase 3: NLP Fundamentals (2 weeks)

Topics:

Tokenization
Lemmatization
Stemming
Stop words
TF-IDF
Bag of Words
Word2Vec
FastText
Transformers basics

Libraries:

NLTK
spaCy
Hugging Face Transformers

Project:

News classifier
Phase 4: LLM Basics (2 weeks)

Understand:

Transformers
Attention
Encoder vs Decoder
GPT
BERT
T5
Llama
Mistral
Gemma

Learn:

Prompt engineering
Temperature
Top-k
Top-p
Context window
Hallucinations

Practice:

OpenAI API
Local models using Ollama

Phase 5: Embeddings (1 week)

Topics:

Vector embeddings
Cosine similarity
Euclidean distance
Dot product

Models:

BGE
E5
MiniLM
OpenAI embeddings

Practice:

Semantic search
Phase 6: Vector Databases (2 weeks)

Learn:

FAISS
Chroma
Pinecone
Weaviate
Milvus
Qdrant

Concepts:

ANN search
HNSW
IVF
Metadata filtering

Project:

Store PDF embeddings
Phase 7: RAG Core Concepts (3 weeks)

Understand:

Document ingestion

↓

Chunking

↓

Embedding

↓

Vector DB

↓

Retriever

↓

LLM

↓

Answer generation

Learn:

Chunking strategies
Recursive chunking
Semantic chunking
Parent-child retrieval
Context compression
Re-ranking
Hybrid search
BM25
Dense retrieval

Frameworks:

LangChain
LlamaIndex
Haystack

Projects:

PDF chatbot
Company document assistant
Phase 8: Advanced Retrieval (2 weeks)

Learn:

Multi-query retrieval
Self-query retrieval
Hybrid retrieval
Ensemble retrieval
Graph RAG
Agentic RAG
Multi-hop RAG
Recursive retrieval
Phase 9: Reranking

Models:

BGE Reranker
Cohere Rerank
Cross Encoder

Understand:

First-stage retrieval
Second-stage reranking
Phase 10: Evaluation (2 weeks)

Metrics:

Recall@k
Precision@k
Hit Rate
MRR
MAP
nDCG
Faithfulness
Context Precision
Answer Relevance

Libraries:

Ragas
DeepEval
TruLens
Phase 11: Fine-Tuning vs RAG

Understand:

When to use RAG
When to fine-tune
LoRA
QLoRA
PEFT
SFT
RLHF
Phase 12: Production RAG

Topics:

Caching
Streaming
Async APIs
Rate limiting
Authentication
Logging
Monitoring
Cost optimization
Prompt versioning

Frameworks:

FastAPI
Docker
Kubernetes (basics)
Redis

Deployment:

AWS
Azure
GCP
Phase 13: Advanced Topics

Learn:

Multimodal RAG
Image RAG
Video RAG
Audio RAG
Knowledge Graph RAG
SQL RAG
Graph Databases
MCP (Model Context Protocol)
AI Agents
Tool Calling
Function Calling
Long-context models
Phase 14: End-to-End Projects

Build these projects:

PDF Chatbot
Research Paper Assistant
Legal RAG
Medical Knowledge Assistant
Resume Question Answering
YouTube Video Chatbot
Website Chatbot
Customer Support Bot
Codebase Chatbot
Multi-document Search Engine
Enterprise Knowledge Base
Multimodal RAG
Agentic RAG System
Graph RAG Application
Recommended Tech Stack
Language: Python
LLM APIs: OpenAI, Anthropic, Google Gemini, Groq
Local models: Ollama, vLLM
Embeddings: BGE, E5, OpenAI
Vector DB: FAISS, Chroma, Qdrant, Pinecone
Frameworks: LangChain, LlamaIndex, Haystack
Backend: FastAPI
Frontend: Streamlit, Gradio, React
Deployment: Docker, Kubernetes
Monitoring: Langfuse, Weights & Biases
Evaluation: Ragas, DeepEval, TruLens
Suggested Timeline
Phase	Duration
Foundations (Python, SQL, Git)	3–4 weeks
ML + NLP + LLM Basics	5–6 weeks
Embeddings + Vector Databases	3 weeks
Core RAG	3 weeks
Advanced Retrieval + Evaluation	4 weeks
Production & Deployment