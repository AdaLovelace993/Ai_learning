## Module 4: Learning Embeddings (How Neural Networks Create Embeddings)

# Chapter 1: The Problem

Suppose your vocabulary contains four words:

| Word  | ID |
| ----- | -- |
| Cat   | 0  |
| Dog   | 1  |
| Tiger | 2  |
| Car   | 3  |


A neural network cannot process text directly.

Instead, each word is mapped to an integer ID.

# Chapter 2: The Embedding Layer

An embedding layer is simply a table of learnable vectors.

| Word  | Initial Embedding   |
| ----- | ------------------- |
| Cat   | [0.42, -0.11, 0.87] |
| Dog   | [-0.23, 0.50, 0.14] |
| Tiger | [0.91, -0.42, 0.05] |
| Car   | [0.18, 0.76, -0.33] |

At this stage, the numbers have no meaning.

# Chapter 3: Forward Propagation

Suppose the sentence is: