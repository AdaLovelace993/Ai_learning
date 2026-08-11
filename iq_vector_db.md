Here’s a vector-search interview question set, arranged from beginner to advanced. I’ll include the kind of answer an interviewer typically expects.

1. Beginner questions

1. What is vector search?
Vector search is a search technique that finds data based on semantic similarity rather than just exact keyword matching.
Text is converted into numerical vectors using an embedding model. When a user submits a query, the query is also converted into a vector. The system then finds the stored vectors that are closest to the query vector.

Document → Embedding → Vector
                         ↑
Query → Embedding ───────┘
              ↓
       Similarity search
              ↓
        Relevant results


2. What is a vector embedding?
An embedding is a numerical representation of data—such as text, images, audio, or code—in a high-dimensional vector space.

For example:

"How do I reset my password?"
        ↓
Embedding model
        ↓
[0.12, -0.43, 0.81, ..., 0.22]

The important property is that semantically similar inputs tend to have similar embeddings.

3. Why do we need embeddings?
Computers can't directly perform mathematical similarity calculations on the meaning of sentences.
Embeddings transform unstructured information into numerical representations that allow us to calculate similarity.

They enable applications such as:
Semantic search
RAG
Recommendation systems
Duplicate detection
Document clustering
Similarity matching
Image search

4. What is the difference between keyword search and vector search?
Keyword search	                Vector search
Matches terms	                Matches semantic meaning
Exact words matter	            Meaning matters
Often uses inverted indexes	    Uses vector indexes
Good for IDs/names/exact terms	Good for natural-language queries

Example:

Query:

"How can I regain access to my account?"

Keyword search might prioritize documents containing "regain" and "access."

Vector search can retrieve:
"To recover your account, use the password reset option."
even though the wording is different.

2. Embedding and similarity questions

5   . How does vector similarity work?

We compare the query vector with document vectors using a similarity or distance metric.

Common metrics include:

Cosine similarity
Dot product
Euclidean distance

For cosine similarity:

cosine similarity=
∥A∥∥B∥
A⋅B
	​


The important intuition is that vectors pointing in similar directions are considered more similar.

a⋅b=a
x
	​

b
x
	​

+a
y
	​

b
y
	​

=∥a∥∥b∥cosθ
a⋅b=4(−1)+1(3)=−1
The angle is obtuse, so the vectors point partly apart and the dot product is negative
Inputs
x, y
r, θ
x, y
r, θ
a
x
	​

a
x
	​

a
y
	​

a
y
	​

b
x
	​

b
x
	​

b
y
	​

b
y
	​

Drag vector a or b
-6
-4
-2
2
4
6
-6
-4
-2
2
4
6
x
y
θ = 94.4°
a = (4, 1)
b = (-1, 3)
Give feedback
6. What is cosine similarity?

Cosine similarity measures the angle between two vectors, rather than primarily their absolute magnitude.

Roughly:

Same direction       → high similarity
Small angle          → high similarity
90°                  → low/zero similarity
Opposite direction   → negative similarity

It's widely used for comparing embeddings.

7. Cosine similarity vs Euclidean distance?

Cosine similarity focuses on the direction of vectors.

Euclidean distance measures the straight-line distance between points.

For example:

A ───────────────→ B
      distance

Cosine:

A ↗
   ↗ B
 angle

If embeddings are normalized, cosine similarity and Euclidean distance become closely related for ranking purposes.

8. What is embedding dimensionality?

If an embedding has 768 dimensions:

[ x₁, x₂, x₃, ..., x₇₆₈ ]

then each input is represented as a point in a 768-dimensional space.

The dimensionality is determined by the embedding model.

Important: Higher dimensionality doesn't automatically mean better embeddings.

9. What is a dense vector?

A dense vector contains meaningful numerical values across most dimensions:

[0.12, -0.41, 0.77, 0.02, -0.18, ...]

This differs from sparse representations where most values are zero.

3. Vector database questions
10. Why do we need a vector database?

Imagine having:

10 million document embeddings

and a user submits a query.

Naively comparing the query against every vector can become expensive.

A vector database/index is designed to perform efficient nearest-neighbor search.

It also typically stores:

Vector
+
Original text/chunk
+
Metadata

For example:

{
    vector: [...],
    text: "Password reset instructions...",
    document: "employee_handbook.pdf",
    page: 42
}
11. What is nearest-neighbor search?

Given a query vector:

Q

we want to find:

V1, V2, V3...

that are closest to Q.

Conceptually:

             V2
            ●

      V1 ●       ● V3
          \     /
           \   /
            ● Q

              ● V4

The closest vectors become the search results.

12. What is ANN?

ANN = Approximate Nearest Neighbor.

Instead of guaranteeing the mathematically exact nearest vectors, ANN algorithms find very good candidates much faster.

This is important when you have millions or billions of vectors.

Common ANN approaches include:

HNSW
IVF
Product Quantization
IVF + PQ
4. HNSW questions
13. What is HNSW?

HNSW = Hierarchical Navigable Small World graph.

It builds a graph of vectors where nearby vectors are connected.

A simplified representation:

Layer 2:

A ───────── D
 \          /
  \        /
   \      /

Layer 1:

A ─ B ─ C ─ D ─ E ─ F
    \   |   /
      G

Search starts from higher-level connections and progressively moves toward the neighborhood containing the nearest vectors.

It's popular because it provides a good trade-off between:

Search speed
Recall
Memory usage
14. What are HNSW parameters?

Two important parameters you'll often hear:

M

Controls the number of connections per node.

Higher M:

More memory
Usually better recall
Potentially better search quality

efSearch

Controls the size of the candidate set explored during search.

Higher efSearch:

Better recall
More computation
Higher latency

Another important construction parameter is efConstruction, which affects how carefully the graph is built.

5. RAG interview questions
15. How does vector search fit into RAG?

A strong interview answer:

In RAG, documents are first split into chunks and converted into embeddings. Those embeddings are stored in a vector index. When a user asks a question, the question is embedded and used to retrieve semantically similar chunks. The retrieved chunks are then provided as context to the LLM, which generates the final answer.

Architecture:

Documents
   ↓
Chunking
   ↓
Embedding
   ↓
Vector DB
   ↑
   │
User Query
   ↓
Embedding
   ↓
Similarity Search
   ↓
Top-K chunks
   ↓
LLM
   ↓
Answer
16. What is chunking?

Chunking means splitting a large document into smaller pieces before embedding.

Instead of:

500-page document
       ↓
   1 embedding

we usually do:

500-page document
       ↓
   2,000 chunks
       ↓
   2,000 embeddings

This makes retrieval more precise.

17. What makes a good chunk?

A good chunk generally contains a coherent piece of information.

Bad:

Chunk 1:
"Employees are eligible..."

Chunk 2:
"...after completing six months..."

The meaning is split.

Better:

Chunk:
"Employees are eligible for benefits after completing six months
of continuous employment."

Chunk size, overlap, document structure, and semantic boundaries all matter.

6. Advanced interview questions
18. What is top-K retrieval?

Instead of returning every matching document, vector search returns the K most similar results.

For example:

K = 5

Query
 ↓
Vector search
 ↓
1. similarity = 0.92
2. similarity = 0.89
3. similarity = 0.86
4. similarity = 0.83
5. similarity = 0.81

These five chunks are then passed to the next stage.

19. What is reranking?

Vector search may retrieve a larger candidate set:

Query
 ↓
Vector search
 ↓
Top 50 candidates
 ↓
Reranker
 ↓
Top 5
 ↓
LLM

A reranker is another model that evaluates the query-document relationship more carefully.

This often improves retrieval quality because the initial vector search is optimized for speed, while the reranker can spend more computation evaluating relevance.

20. What is hybrid search?

Hybrid search combines:

Semantic/vector search
        +
Keyword search

For example:

                Query
                  │
          ┌───────┴───────┐
          ↓               ↓
    Vector search     Keyword search
          ↓               ↓
       Results          Results
          └───────┬───────┘
                  ↓
              Fusion
                  ↓
             Final ranking

This is particularly useful when the query contains:

Product IDs
Names
Error codes
Exact technical terms
Rare terminology
21. What is recall in vector search?

Recall asks:

Of all the truly relevant documents, how many did my retrieval system find?

For example, if there are 10 relevant documents and your system retrieves 8:

Recall=
10
8
	​

=80%

In RAG, poor retrieval recall can cause the LLM to never see the information it needs.

22. What is precision?

Precision asks:

Of the documents I retrieved, how many are actually relevant?

If you retrieve 10 documents and 7 are relevant:

Precision=
10
7
	​

=70%

There is often a trade-off between retrieval recall and precision.

23. How would you improve poor vector-search results?

This is a very common interview question.

A strong answer would be:

I would first determine whether the problem is embedding quality, chunking, retrieval configuration, or ranking. I'd evaluate retrieval using a labeled query-document dataset and metrics such as Recall@K and MRR. Then I'd experiment with chunk size and overlap, embedding models, similarity metrics, metadata filtering, hybrid search, query rewriting, and reranking.

In practice:

Poor retrieval
     ↓
Check evaluation data
     ↓
Check chunking
     ↓
Check embeddings
     ↓
Check filters
     ↓
Tune ANN parameters
     ↓
Try hybrid search
     ↓
Add reranking
24. Scenario-based questions

These are particularly useful for AI Engineer / GenAI interviews.

Scenario 1

You have 10 million documents. Vector search is too slow. What would you do?

Expected topics:

ANN indexing
HNSW/IVF
Sharding
Filtering
Quantization
Hardware
Index tuning
Top-K tuning
Caching
Scenario 2

Your RAG system retrieves irrelevant documents. How do you debug it?

Discuss:

Inspect retrieved chunks.
Check chunking.
Evaluate embedding model.
Check query formulation.
Test similarity metric.
Add metadata filtering.
Try hybrid search.
Add reranking.
Measure Recall@K / Precision@K.
Scenario 3

Exact product IDs aren't being retrieved correctly by semantic search. What would you change?

Excellent answer:

I wouldn't rely purely on semantic vector search. Product IDs are lexical/exact-match information, so I'd introduce keyword or BM25 retrieval and combine it with vector retrieval using hybrid search.

Scenario 4

Your vector database returns relevant documents, but the LLM still gives incorrect answers. Is vector search necessarily the problem?

No.

The retrieval pipeline could be working correctly while the generation stage fails.

You need to separate:

Retrieval quality
        vs
Generation quality

Evaluate whether the correct information actually reached the LLM.

25. The questions I'd prioritize for an interview

If you have limited preparation time, master these 15:

What is vector search?
What is an embedding?
How are embeddings generated?
Why are embeddings useful?
What is cosine similarity?
Cosine similarity vs dot product vs Euclidean distance?
What is a vector database?
What is ANN?
Explain HNSW.
What is top-K?
What is chunking?
How does vector search work in RAG?
What is hybrid search?
What is reranking?
How would you troubleshoot poor retrieval?

If you can answer those clearly—with an architecture diagram and a concrete example—you'll have a strong foundation for vector-search/RAG interviews.