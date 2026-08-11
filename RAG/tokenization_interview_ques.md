Interview questions on Tokenization:
Beginner Level
What is tokenization?
Why is tokenization important in NLP?
What is a token?
What are the different types of tokenization?
Explain word tokenization with an example.
Explain character tokenization with an example.
What is subword tokenization?
Why do modern LLMs prefer subword tokenization over word tokenization?
What is the difference between a word and a token?
Can one word contain multiple tokens? Give an example.
Why can't LLMs process raw text directly?
What happens after tokenization?
What is a tokenizer?
What is a vocabulary in tokenization?
What is a token ID?
Intermediate Level
Explain the complete tokenization pipeline.
What is text normalization in tokenization?
What are the advantages and disadvantages of word tokenization?
What are the advantages of subword tokenization?
Explain Byte Pair Encoding (BPE).
Explain WordPiece tokenization.
Explain the Unigram Language Model tokenizer.
What is byte-level tokenization?
What are special tokens in LLMs?
What are padding tokens?
What is an end-of-sequence (EOS) token?
What is a beginning-of-sequence (BOS) token?
What is an unknown (UNK) token?
How are token IDs generated?
Why is tokenization language-dependent?
How does tokenization affect model performance?
What happens if a word is not present in the tokenizer's vocabulary?
Why are punctuation marks often treated as separate tokens?
What is vocabulary size?
How does tokenization affect memory usage?
Advanced Level
Explain the mathematics behind Byte Pair Encoding.
Compare BPE, WordPiece, and Unigram tokenization.
Why does GPT use byte-level BPE?
Why doesn't GPT rely on an UNK token?
How is a tokenizer trained?
What are merge operations in BPE?
Explain greedy tokenization.
How does tokenization impact inference speed?
How does tokenization influence context length?
Why do different LLMs produce different token counts for the same sentence?
Explain reversible tokenization.
What challenges arise when tokenizing multilingual text?
How does tokenization affect embedding generation?
How do emojis and Unicode characters affect tokenization?
Why are rare words split into multiple subword tokens?
Scenario-Based Questions
A user enters a word that is not in the vocabulary. How will the tokenizer handle it?
Why does "playing" become "play" + "ing" in some tokenizers?
Why can the same sentence produce different token counts in GPT and another LLM?
What happens if tokenization is skipped?
Why do token limits matter in ChatGPT and other LLMs?
If an LLM supports 128,000 tokens, what does that mean?
How does tokenization affect API costs for LLMs?
How would you tokenize code differently from natural language?
How would you tokenize Chinese or Japanese text, where words are not separated by spaces?
How would you design a tokenizer for a new language?
Interview Questions Specifically for LLMs
Explain the role of tokenization in an LLM.
How do tokens become embeddings?
Is tokenization part of the Transformer model?
What is the relationship between tokenization and attention?
How does tokenization influence the context window?
Why is tokenization performed before embeddings?
What are positional embeddings, and how do they relate to tokens?
Why are tokens represented by IDs instead of strings?
How does the tokenizer impact the quality of generated text?
Can two different tokenizers produce different outputs from the same model? Why or why not?