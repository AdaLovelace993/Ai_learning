# Context window:
* A context window is the maximum amount of information (measured in tokens) that an LLM can "see" and reason over at one time.

Think of it as the model's RAM, not its hard disk.

RAM stores temporary data while a program runs.
Context window stores temporary information while the LLM generates a response.

After the response is finished, the context is discarded unless the application sends it again in the next request.

                  Context Window

 ------------------------------------------------------
| System Prompt                                        |
| User Prompt                                          |
| Previous Chat                                        |
| Documents                                             |
| Code                                                   |
| Retrieved Knowledge (RAG)                              |
| Images (converted into tokens)                         |
|--------------------------------------------------------|
|                LLM Generates Output                     |
 ------------------------------------------------------

# What counts toward the context window?

* Everything the model processes in a request contributes to the context window, including:

Your current prompt
Previous messages in the conversation (if they're included)
System instructions
Documents or files you provide
The model's own generated response

All of this is measured in tokens, not words.

# What are tokens?

* A token is a small unit of text. Roughly:

1 token ≈ ¾ of an English word on average
100 tokens ≈ 75 words
1,000 tokens ≈ 750 words

* The exact number depends on the language and content.

* Example

Suppose an LLM has a 128,000-token context window.

If your conversation currently contains:

Previous messages: 40,000 tokens
Uploaded document: 50,000 tokens
Current prompt: 2,000 tokens

Then:

Total used = 92,000 tokens
Remaining space = about 36,000 tokens for the model's reply and any additional input.

# What happens when the limit is reached?

If the total input exceeds the context window, the system must do one or more of the following:

Drop the oldest parts of the conversation
Truncate documents
Summarize earlier content
Reject the request if it cannot fit

The exact behavior depends on the application using the LLM.

# Why is a larger context window useful?

A larger context window allows the model to:

Read longer documents (books, reports, codebases)
Remember more of a conversation
Compare multiple documents at once
Perform complex reasoning that depends on information spread across many pages

For example:

A 4,000-token model might only handle a few pages of text.
A 128,000-token model can process the equivalent of hundreds of pages in a single request.

# Components of a Context Window
Total Context

=
System Prompt
+
Developer Prompt
+
Conversation History
+
User Input
+
Retrieved Documents
+
Function Definitions
+
Images
+
Expected Output Tokens

9. How Can We Increase the Context Window?

# You generally cannot increase the context window of a deployed model yourself. It is an architectural property of the model.

What you can do is:

Option 1. Use a model with a larger context

Option 2. Compress prompts

Option 3. Chunk documents

Option 4. Use Retrieval-Augmented Generation (RAG)

Option 5. Conversation summarization

Avoid unnecessary text.
Use structured prompt.
Managing long conversaions

13. Using RAG to Reduce Context

Instead of
Entire Database -> LLM
User Question->Embedding Model->Vector Database->Top-k Relevant Chunks->LLM

14. Estimating Token Usage

With libraries such as tiktoken (for OpenAI-compatible tokenization), you can estimate token counts before sending a request.
# code:
import tiktoken

enc = tiktoken.encoding_for_model("gpt-4")

text = open("book.txt").read()

tokens = enc.encode(text)

print(len(tokens))

15. Common Mistakes
Mistake	Better approach
Sending an entire database	                        Retrieve only relevant chunks (RAG)
Keeping every chat message forever	                Periodically summarize older history
Repeating long instructions in every prompt	        Put stable instructions in the system prompt
Asking multiple unrelated questions in one prompt	Split into focused requests when practical
Ignoring token usage	                            Estimate and monitor token counts

16. Advanced Techniques

As applications scale, developers combine several techniques:

* Sliding window: Keep only the most recent messages.
* Hierarchical summarization: Summarize summaries to preserve long-term context efficiently.
* Semantic retrieval (RAG): Retrieve only documents relevant to the current query.
* Prompt compression: Rewrite verbose context into a shorter form while preserving key facts.
* Context caching (provider-specific): Some APIs can cache repeated prompt prefixes to reduce latency and cost. Availability depends on the provider.