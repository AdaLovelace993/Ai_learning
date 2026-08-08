# Tokenization:
* Tokenization is the process of converting a sequence of characters (text) into a sequence of tokens, where each token represents a meaningful unit such as a word, subword, punctuation mark, character, or special symbol.
# pipeline
Text -> Tokenization -> Tokens -> Toekn Ids-> Embeddings -> Language Model

# What is a Token?
* A token is the smallest unit of text that the tokenizer chooses to represent.
Depending on the tokenizer, a token may be:
* A whole word
* Part of a word (subword)
* A single character
* A punctuation mark
* A number
* A special symbol

# Components of Tokenization
Tokenization involves several stages.
1. Input Text
* The tokenizer receives raw text.

2. Text Normalization (Optional)
* Some tokenizers first normalize the text to make processing more consistent.
    Apple -> apple
* removing extra space, unicode normalization, cleaning

3. Splitting Text into Tokens
* The tokenizer divides the text into meaningful pieces.
Ex: Artifical Intelligence -> ["Artifical","Intelligence"] or ["Art","ifical","Intelligence"]

4. Vocabulary Lookup
* Every tokenizer has a vocabulary, which is a predefined list of valid tokens.
Ex: the     43
    cat     67
    is      78
    better  32
    than    54
    dog     52

5. Unknown Words
* If a complete word is not in the vocabulary, the tokenizer often breaks it into smaller known pieces rather than treating it as entirely unknown.

# Types of Token
A. Word Tokenization
* Each word becomes one token.

B. Character Tokenization
* Each character becomes a token.

C. Subword Tokenization (Most Common in Modern LLMs)

# Popular Tokenization Algorithms

1. Byte Pair Encoding (BPE)
* Starts with individual characters and repeatedly merges the most common adjacent pairs.
l o w -> lo w -> low

2. WordPiece
WordPiece selects token combinations that maximize the probability of the training data rather than simply merging the most frequent pairs.
playing -> play + ###ing

3. Unigram Language Model
This approach begins with many possible subwords and removes the least useful ones until an efficient vocabulary remains. It can produce different valid tokenizations based on learned probabilities.

4. Byte-Level Tokenization
Instead of starting from characters or words, this method operates on bytes, allowing it to represent virtually any text without an "unknown" token.

# Special Tokens

* Tokenizers often include reserved tokens with specific purposes.

Examples include:
* Beginning of sequence
* End of sequence
* Padding
* Unknown token (for some tokenizers)
* Mask token (used in some training methods)

These tokens help the model understand document boundaries, fixed-length batches, or training tasks.

# Why Token Count Matters

* LLMs usually limit input by tokens, not words.

* For example:
100 words may correspond to roughly 120–150 tokens, depending on the language and tokenizer.
Long or uncommon words may split into several tokens.
The context window of an LLM is measured in tokens, so tokenization directly affects how much text the model can process at once.