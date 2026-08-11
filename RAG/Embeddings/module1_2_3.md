# Why embeddings:
Traditional computers only understand numbers. Embeddings convert words, images, or other data into numbers in a way that preserves meaning.

* One-hot vectors do not capture relationships.They cannot represent meaning or similarity.They also become inefficient with very large vocabularies.

* Embeddings use dense vectors instead instead of one-hot vectors.
Ex: cat, dog and tiger are close
Cat    = [0.91,0.22,0.71]
Dog    = [0.88,0.20,0.75]
Tiger  = [0.95,0.18,0.80]
Car    = [0.05,0.97,0.12]

* Similar concepts are placed near each other.

# SImilarity
Consider these example vectors:
Cat = [2,3]
Dog = [2.1,3.2]
Car = [8,9]

Distance between Cat and Dog is small.
Distance between Cat and Car is large.
That means Cat and Dog are more similar.

# Why AI Uses Embeddings

* Many AI applications rely on embeddings because they capture meaning:

* Search
* Chatbots
* Recommendations
* Translation
* Face recognition
* Image search

# Mini Project: Manual Semantic Search
* Goal

Build a small search engine that returns the most semantically similar document.

Dataset:

documents = {
    "doc1": "Cats are wonderful pets.",
    "doc2": "Dogs are loyal animals.",
    "doc3": "Cars need fuel.",
    "doc4": "Tigers live in forests."
}

* Step 1: Assign Example Embeddings

embeddings = {
    "doc1": [0.90, 0.10],
    "doc2": [0.88, 0.15],
    "doc3": [0.10, 0.95],
    "doc4": [0.95, 0.05]
}

* Step 2: Query Embedding

Assume the query is: ""feline"

assign query : query = [0.92, 0.08]

* Step 3: Compute Euclidean Distance

For each document:

distance= root of (x1-x2) ka square + (y1-y2) ka square

for doc1 : query = [0.92, 0.08]

doc1 = [0.90, 0.10]

distance = √((0.92-0.90)² + (0.08-0.10)²)
         = √(0.0004 + 0.0004)
         ≈ 0.028
         
Document	    Distance	Rank
doc1 (Cats)	    0.028	    1
doc4 (Tigers)	0.042	    2
doc2 (Dogs)	    0.081	    3
doc3 (Cars)	    1.195	    4	​

* The search engine correctly identifies the most relevant documents as those about cats and tigers.

Python code:
import math

documents = {
    "doc1": [0.90, 0.10],
    "doc2": [0.88, 0.15],
    "doc3": [0.10, 0.95],
    "doc4": [0.95, 0.05]
}

query = [0.92, 0.08]

def distance(a, b):
    return math.sqrt(sum((x - y) ** 2 for x, y in zip(a, b)))

results = []

for name, vector in documents.items():
    results.append((name, distance(query, vector)))

results.sort(key=lambda x: x[1])

for name, dist in results:
    print(f"{name}: {dist:.3f}")


----------------------------------------------------------------------------------------------------------------

Module 2:

# Chapter 1: What Is a Vector?

* A vector is simply an ordered list of numbers.
Ex: 
[2, 5]
[1, 7, 3]
[0.91, 0.12, 0.83]

An embedding is just a vector with many dimensions (for example, 384, 768, or 1536 numbers).

Example

Suppose an AI represents words like this:

Word	    Vector
Cat	       [2, 3]
Dog	       [3, 4]
Car	       [9, 8]

# Chapter 2: Dimensions

The number of values in a vector is called its dimension.

[5]                  → 1D
[2,4]                → 2D
[1,5,9]              → 3D
[0.21,0.34,...768]   → 768D

* Vector addition in python :

A = [2,3]
B = [5,1]

C = [A[i] + B[i] for i in range(len(A))]
print(C)

* vector subtraction

A = [8,6]
B = [2,4]

print([A[i]-B[i] for i in range(len(A))])

* scalar multiplication

A = [3,4]

print([x*2 for x in A])

* Vector magnitude

The magnitude (also called the L2 norm) is the length of a vector.
A = square root of (x1 ka square + x2 ka square)

* Chapter 7: Euclidean Distance

Euclidean distance is the straight-line distance between two vectors.
 d(A,B) = square root of summation of (Ai-Bi)

code:

import math

A = [2,3]
B = [3,4]

distance = math.sqrt(sum((a-b)**2 for a,b in zip(A,B)))

print(distance)

Real AI example:
Cat = [1,2]

Dog = [2,3]

Car = [8,9]

Distances from Cat:

Pair	Distance
Cat → Dog	1.414
Cat → Car	9.899

The smaller distance means Cat is closer to Dog than to Car.

* Chapter 8: Manhattan Distance

Instead of the straight-line distance, Manhattan distance sums the absolute differences.
 |x1-x2| + |y1-y2|

Manhattan distance is useful in some optimization and grid-based problems, though Euclidean distance is more common for embeddings.

* Chapter 9: Dot Product

The dot product multiplies corresponding elements and adds the results.
    A⋅B=∑Ai​Bi
    
-> Python 
A = [1,2]
B = [3,4]

dot = sum(a*b for a,b in zip(A,B))

print(dot)​

* Why It Matters
The dot product is used extensively in neural networks and similarity calculations. A larger value often suggests greater similarity when vectors are normalized.

* Chapter 10: Cosine Similarity
Cosine similarity compares the direction of vectors rather than their length.

cos theta = A.B/ ||A|| ||B||

code:
import math

A = [1,2]
B = [3,4]

dot = sum(a*b for a,b in zip(A,B))

normA = math.sqrt(sum(a*a for a in A))
normB = math.sqrt(sum(b*b for b in B))

cosine = dot/(normA*normB)

print(cosine)


# Mini Project: Nearest Neighbor Search

Goal

-> Given a query vector, find the most similar document.

documents = {
    "Cat": [1,2],
    "Dog": [2,3],
    "Tiger": [1.2,2.1],
    "Car": [8,9]
}

query = [1.1,2.0]

* Step 1: Distance Function

import math

def euclidean(a, b):
    return math.sqrt(sum((x-y)**2 for x,y in zip(a,b)))

* Step 2: Compute Distances

results = []

for name, vector in documents.items():
    d = euclidean(query, vector)
    results.append((name, d))

* Step 3: Sort by Distance

results.sort(key=lambda x: x[1])

for name, distance in results:
    print(name, round(distance, 3))

Output: 
Tiger 0.141
Cat    0.100
Dog    1.345
Car    9.831

The closest vectors represent the most semantically similar items.

# Module Summary

You now know the mathematical building blocks behind embeddings:

* Vectors represent data numerically.
* Magnitude measures vector length.
* Euclidean distance measures how close vectors are.
* Manhattan distance measures grid-like distance.
* Dot product measures alignment and is widely used in neural networks.
* Cosine similarity compares vectors based on direction, making it a standard choice for semantic search.
* Normalization ensures fair comparisons by removing the effect of vector length.


--------------------------------------------------------------------------------------------------------------

Module 3:

# Chapter 1: What is an Embedding Space?

Imagine every word is a point on a map.

Instead of cities, the map contains concepts.
AI converts each word into coordinates.

# Chapter 2: High-Dimensional Space

Real embeddings are not 2D.

MiniLM 384 dimensions
BERT 768 dimensions
OpenAI text embeddings 1536 dimensions

# Chapter 3: Neighborhoods

Nearby vectors usually have similar meanings.

# Chapter 4: Clusters

A cluster is a group of nearby embeddings.

# Chapter 5: Semantic Directions

One of the most interesting properties of embeddings is that moving in a certain direction can represent a meaningful change.

# Chapter 6: The Curse of Dimensionality
* High-dimensional spaces have challenges.
Consequences:

Searching becomes slower.
Distances become less informative.
More memory is required.

This is known as the curse of dimensionality.

## How AI Solves This

Instead of checking every vector, AI uses Approximate Nearest Neighbor (ANN) algorithms.

Popular libraries include:

FAISS
HNSW
Annoy
ScaNN

These provide much faster searches with minimal loss in accuracy.

# Chapter 7: Visualizing Embeddings

A 768-dimensional vector cannot be plotted directly.

Visualization techniques reduce dimensions while preserving structure.

* PCA (Principal Component Analysis)

PCA projects data into a smaller number of dimensions while retaining as much variance as possible.

Best for:

Linear relationships
Fast visualization

* t-SNE

t-SNE emphasizes preserving local neighborhoods.

Good for:

Discovering clusters
Word embeddings
Small datasets

* UMAP

UMAP is often faster than t-SNE and preserves both local and some global structure.

Widely used for:

Large embedding datasets
Interactive visualization