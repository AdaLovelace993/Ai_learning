# Encoder vs decoder
* The terms encoder and decoder are used throughout AI, but in the context of transformers, they refer to two different neural network components with different purposes.

A useful way to think about them is:

* Encoder = Understands information
* Decoder = Generates information

# What Does an Encoder Do?
* An encoder converts raw input into a rich numerical representation that captures:

    Meaning
    Grammar
    Relationships between words
    Context
    Long-range dependencies

# Encoder Workflow
* Step 1: Tokenization
The cat sat. -> ["The", "cat", "sat"] -> [45, 728, 119]

* Step 2: Embedding : Each token ID becomes a vector.
45 -> [0.24, -0.15, 0.87, ...]

* Step 3: Positional Encoding: Since transformers process all tokens simultaneously, they need positional information.
        Position vectors are added to the embeddings.
Word      Position

The          0

cat          1

sat          2

* Step 4: Self-Attention : This is where the encoder becomes powerful.
"The animal didn't cross the road because it was tired."
The encoder computes attention.
it
 │
 ├────► animal
 │
 ├────► road
 │
 └────► cross

* Step 5: Feed Forward Network: Each contextual vector passes through a small neural network.

* Step 6: Repeat: One encoder layer is useful.Many encoder layers are much better.

* Encoder Output: The encoder does not produce words.It produces contextual vectors.

# Applications of Encoder Models

* Encoder-only models (like BERT) excel at understanding tasks:

Sentiment analysis
Spam detection
Search ranking
Text classification
Named Entity Recognition (NER)
Question answering (extractive)
Semantic search
Text embeddings

These tasks require understanding the input rather than generating new text.