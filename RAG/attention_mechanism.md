# attention_mechanism:
The attention mechanism in AI is a technique that allows a model to focus on the most relevant parts of an input when producing an output. It is a core idea behind modern deep learning systems, especially Transformers (the architecture behind many large language models).

How attention works (basic idea)

For each piece of input (such as a word), the model creates three vectors:

Query (Q) – what the current word is looking for
Key (K) – what each word offers as information
Value (V) – the actual information carried by each word

The model compares queries with keys to calculate attention scores:


# Types of attention
* Self-attention
A sequence attends to itself.
Used heavily in Transformers.
Helps models understand relationships between words, even far apart.
* Cross-attention
One sequence attends to another.
Used in tasks like machine translation and image-text models.
* Multi-head attention
Multiple attention mechanisms run in parallel.
Each "head" can learn different relationships:
    grammar relationships
    topic relationships
    positional relationships

# Why attention is important

Before attention, models like RNNs processed text sequentially and struggled with long-range dependencies. Attention enables:

    Better understanding of long contexts
    Parallel processing during training
    Improved translation, summarization, and question answering
    Powerful language and vision models

# Where attention is used
Large language models (LLMs) such as GPT-style models
    Machine translation
    Image recognition (Vision Transformers)
    Speech recognition
    Recommendation systems
    Multimodal AI (text + images + audio)

# develop attention mechanism using python
* pip install torch
* implement attention mechanism
* code::
---------------------
import torch
import torch.nn.functional as F

def attention(query, key, value):
    """
    Scaled Dot-Product Attention

    query: (batch_size, sequence_length, d_k)
    key:   (batch_size, sequence_length, d_k)
    value: (batch_size, sequence_length, d_v)
    """

    d_k = query.size(-1)

    # Calculate attention scores
    scores = torch.matmul(query, key.transpose(-2, -1))

    # Scale scores
    scores = scores / torch.sqrt(torch.tensor(d_k, dtype=torch.float32))

    # Convert scores into probabilities
    attention_weights = F.softmax(scores, dim=-1)

    # Weighted sum of values
    output = torch.matmul(attention_weights, value)

    return output, attention_weights


# Example input
batch_size = 1
sequence_length = 5
embedding_size = 8

# Random Query, Key, Value vectors
query = torch.rand(batch_size, sequence_length, embedding_size)
key = torch.rand(batch_size, sequence_length, embedding_size)
value = torch.rand(batch_size, sequence_length, embedding_size)

# Apply attention
output, weights = attention(query, key, value)

print("Attention Output:")
print(output)

print("\nAttention Weights:")
print(weights)

-----------------------------


### build full Transformer-style attention system.

# A full Transformer-style attention system is built by combining several components:

* Input embeddings – convert tokens into vectors
* Positional encoding – add information about word order
* Multi-head self-attention – allow each token to attend to others
* Feed-forward network – process representations further
* Residual connections + Layer Normalization – stabilize training
* Stack multiple Transformer blocks
* Output layer – produce predictions (for example, next-token prediction)

1. Overall Transformer Block

Input Tokens
     |
     v
Embedding + Positional Encoding
     |
     v
+-----------------------------+
| Multi-Head Self Attention   |
+-----------------------------+
     |
     v
 Add & Layer Normalization
     |
     v
+-----------------------------+
| Feed Forward Network        |
+-----------------------------+
     |
     v
 Add & Layer Normalization
     |
     v
Output Representation

2. Install library - pytorch

3. Token Embedding
Computers cannot understand words directly. We convert words into vectors.

* Example:

"I love AI"

becomes:

[
 [0.2, 0.5, 0.1, ...],
 [0.7, 0.3, 0.9, ...],
 [0.4, 0.8, 0.2, ...]
]

* Code:
import torch
import torch.nn as nn

vocab_size = 10000
embedding_dim = 128

embedding = nn.Embedding(
    vocab_size,
    embedding_dim
)

# Example tokens
tokens = torch.tensor([
    [12, 45, 78, 90]
])

x = embedding(tokens)

print(x.shape)

4. Positional Encoding

Attention does not naturally know word order.
We add position information.
* Code::
-----------------------------------------------------
import math

class PositionalEncoding(nn.Module):

    def __init__(self, d_model, max_length=5000):
        super().__init__()

        position = torch.arange(
            max_length
        ).unsqueeze(1)

        div_term = torch.exp(
            torch.arange(0,d_model,2)
            *
            (-math.log(10000.0)/d_model)
        )

        pe = torch.zeros(
            max_length,
            d_model
        )

        pe[:,0::2] = torch.sin(
            position * div_term
        )

        pe[:,1::2] = torch.cos(
            position * div_term
        )

        self.register_buffer(
            "pe",
            pe.unsqueeze(0)
        )


    def forward(self,x):

        return x + self.pe[:,:x.size(1)]

---------------------------------------------

5. Multi-Head Self Attention
* Instead of one attention calculation, Transformers use multiple attention heads

* Code
----------------------------------------------------
class MultiHeadAttention(nn.Module):

    def __init__(
        self,
        d_model,
        heads
    ):
        super().__init__()

        self.heads = heads

        self.head_dim = d_model // heads

        self.query = nn.Linear(
            d_model,
            d_model
        )

        self.key = nn.Linear(
            d_model,
            d_model
        )

        self.value = nn.Linear(
            d_model,
            d_model
        )

        self.output = nn.Linear(
            d_model,
            d_model
        )


    def forward(self,x):

        batch, seq, dim = x.shape


        Q = self.query(x)
        K = self.key(x)
        V = self.value(x)


        # Split into attention heads

        Q = Q.reshape(
            batch,
            seq,
            self.heads,
            self.head_dim
        ).transpose(1,2)


        K = K.reshape(
            batch,
            seq,
            self.heads,
            self.head_dim
        ).transpose(1,2)


        V = V.reshape(
            batch,
            seq,
            self.heads,
            self.head_dim
        ).transpose(1,2)


        scores = torch.matmul(
            Q,
            K.transpose(-2,-1)
        )


        scores /= self.head_dim ** 0.5


        weights = torch.softmax(
            scores,
            dim=-1
        )


        attention = torch.matmul(
            weights,
            V
        )


        attention = attention.transpose(
            1,2
        ).reshape(
            batch,
            seq,
            dim
        )


        return self.output(attention)

-----------------------------------------------

6. Feed Forward Network

* After attention, every token goes through a small neural network.
* code: 
------------------------------------------
class FeedForward(nn.Module):

    def __init__(self,d_model):

        super().__init__()

        self.network = nn.Sequential(

            nn.Linear(
                d_model,
                d_model*4
            ),

            nn.ReLU(),

            nn.Linear(
                d_model*4,
                d_model
            )
        )


    def forward(self,x):

        return self.network(x)

----------------------------------------

7. Complete Transformer Block

Now combine attention and feed-forward layers.
------------------------------------------------
class TransformerBlock(nn.Module):

    def __init__(
        self,
        d_model,
        heads
    ):
        super().__init__()

        self.attention = MultiHeadAttention(
            d_model,
            heads
        )


        self.feed_forward = FeedForward(
            d_model
        )


        self.norm1 = nn.LayerNorm(
            d_model
        )

        self.norm2 = nn.LayerNorm(
            d_model
        )


    def forward(self,x):

        attention_output = self.attention(x)

        x = self.norm1(
            x + attention_output
        )


        ff_output = self.feed_forward(x)

        x = self.norm2(
            x + ff_output
        )

        return x

------------------------------------------------

8. Stack Multiple Transformer Layers

A real model uses many blocks.

Example:

GPT-3:
96 Transformer blocks

Small model:
6-12 blocks

Code:

class Transformer(nn.Module):

    def __init__(
        self,
        vocab_size,
        d_model,
        heads,
        layers
    ):

        super().__init__()


        self.embedding = nn.Embedding(
            vocab_size,
            d_model
        )


        self.position = PositionalEncoding(
            d_model
        )


        self.layers = nn.ModuleList(
            [
             TransformerBlock(
                 d_model,
                 heads
             )
             for _ in range(layers)
            ]
        )


    def forward(self,tokens):

        x = self.embedding(tokens)

        x = self.position(x)


        for layer in self.layers:

            x = layer(x)


        return x
9. Test the Transformer

Create fake input:

model = Transformer(
    vocab_size=10000,
    d_model=128,
    heads=8,
    layers=6
)


tokens = torch.tensor(
    [
        [10,25,78,100,55]
    ]
)


output = model(tokens)


print(output.shape)

Output:

torch.Size([1,5,128])

Meaning:

1     = batch size

5     = number of words

128   = learned representation
10. Adding a Language Model Output Layer

For GPT-style next-word prediction:

class LanguageModel(nn.Module):

    def __init__(self, transformer):

        super().__init__()

        self.transformer = transformer

        self.output = nn.Linear(
            128,
            10000
        )


    def forward(self,tokens):

        x = self.transformer(tokens)

        logits = self.output(x)

        return logits

Output:

[
 token1 probabilities,
 token2 probabilities,
 token3 probabilities
]

Example:

Input:

"The cat"

Model predicts:

sat : 72%
ran : 10%
slept : 8%