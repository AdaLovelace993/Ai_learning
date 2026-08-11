Beginner-Level Questions
1. What is a context window in an LLM?

A context window is the maximum amount of information an LLM can process at a single time. It is measured in tokens and includes the input prompt, system instructions, conversation history, retrieved documents, tool definitions, and the generated output.

Example:

Context Window = Input Tokens + Output Tokens

If a model has a 128K token context window, the total input and output cannot exceed 128K tokens.

2. What is the difference between context window and model memory?

Expected answer:

A context window is temporary working memory available during a single request.

Model memory is a separate mechanism that stores information across sessions.

Example:

Context Window:
Question → Process → Answer → Gone

Memory:
User preference → Stored → Used later

LLMs do not automatically remember previous conversations unless the application stores and sends the information again.

3. What is a token and why does it matter for context windows?

Expected answer:

A token is the basic unit of text processed by an LLM.

Tokens can represent:

Words
Parts of words
Punctuation
Code symbols

The context window limit is measured in tokens, not characters or words.

Example:

"Artificial Intelligence"

may become:

["Artificial", " Intelligence"]

Two tokens.

4. What are the components of a context window?

Expected answer:

A context window contains:

System Instructions
+
Developer Instructions
+
Conversation History
+
User Prompt
+
Retrieved Documents
+
Tool Definitions
+
Images/Multimodal Inputs
+
Model Response
5. Does a larger context window always make an LLM better?

Expected answer:

No.

A larger context window allows the model to access more information, but too much irrelevant information can reduce performance.

Problems include:

More noise
Higher cost
Slower responses
Lost attention on important details

Relevant context is usually better than maximum context.

Intermediate-Level Questions
6. What happens when the context window limit is exceeded?

Expected answer:

The request cannot fit into the model's context window.

Possible handling strategies:

Remove older messages
Summarize previous conversation
Reduce document size
Retrieve fewer documents
Use a larger context model

Example:

Limit = 32K tokens

Current:
31K tokens

New request:
5K tokens

Total:
36K tokens

Result:
Too large
7. How do you calculate available output tokens?

Expected answer:

Formula:

Available Output Tokens =
Maximum Context Window
-
Input Tokens

Example:

Model Context:
128K

Prompt:
100K

Available Output:
28K
8. How do you measure token usage?

Expected answer:

Use tokenizer libraries.

Example:

import tiktoken

encoder = tiktoken.encoding_for_model("gpt-4")

text = "Explain context windows"

tokens = encoder.encode(text)

print(len(tokens))

Output:

4 tokens
9. Why does conversation history consume context?

Expected answer:

Because LLMs are stateless.

Every API request sends the conversation again:

[
 {
  "role":"system",
  "content":"You are an assistant"
 },
 {
  "role":"user",
  "content":"Question 1"
 },
 {
  "role":"assistant",
  "content":"Answer 1"
 }
]

The model sees the complete sequence every time.

10. How do you manage long conversations?

Expected answer:

Common strategies:

1. Sliding Window

Keep only recent messages.

Old messages removed

Recent messages kept
2. Summarization

Convert:

100 messages

↓

500-token summary
3. Memory Store

Store important facts separately.

Example:

User likes Python
User works on AI projects
4. Retrieval

Retrieve only relevant previous information.

Advanced-Level Questions
11. Explain context window management in RAG systems.

Expected answer:

In Retrieval-Augmented Generation, you do not put the entire knowledge base into the context window.

Architecture:

User Question

       |
       v

Embedding Model

       |
       v

Vector Database

       |
       v

Relevant Documents

       |
       v

LLM Context Window

       |
       v

Answer

Only the most relevant chunks are inserted.

12. How do you decide the number of documents to retrieve in RAG?

Expected answer:

Use:

Token budget
Document relevance score
Chunk size
Query complexity

Example:

Context limit:
16K tokens

System prompt:
2K

Question:
500

Available:
13.5K

Retrieve:
5 documents × 2000 tokens
13. What is context compression?

Expected answer:

Context compression reduces token size while preserving important information.

Example:

Before:

100 pages of documents

After:

2-page summary containing key facts

Methods:

Summarization
Removing redundant text
Extracting key facts
Semantic compression
14. What is the "lost in the middle" problem?

Expected answer:

LLMs often perform better on information placed at the beginning or end of a prompt.

Important information buried in the middle may receive less attention.

Example:

Important instruction

100 pages of text

Critical information

The model may overlook information inside the middle.

Solutions:

Put important instructions at the beginning/end
Reduce unnecessary context
Use retrieval ranking
15. How would you design a chatbot that supports million-word conversations?

**Expected answer:

Do not keep the entire conversation in context.

Architecture:

Conversation

      |
      |
Short-term Memory
(last 10 messages)

      +

Long-term Memory
(Vector Database)

      +

Summary Memory

      |
      v

LLM Context

The model receives only relevant information.

Coding Interview Questions
16. Write code to truncate conversation history based on token limit.
Expected solution:
import tiktoken


def count_tokens(messages, model="gpt-4"):
    encoder = tiktoken.encoding_for_model(model)

    text = ""

    for m in messages:
        text += m["content"]

    return len(encoder.encode(text))


def trim_messages(messages, max_tokens):

    while count_tokens(messages) > max_tokens:
        messages.pop(1)

    return messages

Explanation:

Preserve system message
Remove oldest user/assistant messages
Maintain token budget
17. Implement conversation summarization.

Example:

def manage_memory(messages):

    if token_count(messages) > 50000:

        summary = summarize(
            messages[:-10]
        )

        messages = [
            {
            "role":"system",
            "content":summary
            }
        ] + messages[-10:]

    return messages
18. How would you optimize an expensive prompt?

Interview answer:

I would:

Measure token usage
Remove redundant instructions
Compress documents
Use RAG
Reduce retrieved chunks
Cache repeated prompts
Use smaller models for simple tasks
19. How does context window affect LLM cost?

Answer:

Most APIs charge based on tokens.

More context means:

More tokens
      |
      v
Higher cost
      |
      v
Higher latency

Optimization reduces both cost and response time.

20. Design a production architecture for long-document question answering.

Expected answer:

PDF Upload

    |
    v

Document Parser

    |
    v

Chunking

    |
    v

Embedding Generation

    |
    v

Vector Database

    |
    v

User Question

    |
    v

Similarity Search

    |
    v

Context Builder

    |
    v

LLM

    |
    v

Answer
Scenario-Based Interview Questions
21. Your chatbot becomes slower after 100 messages. Why?

Answer:

Because the context window grows.

Every request contains:

Old messages
+
New message

Solutions:

Summarization
Memory management
Sliding window
Retrieval-based history
22. Your RAG chatbot gives incorrect answers even though documents are correct. What could be wrong?

Possible causes:

Too many retrieved chunks
Poor chunking
Context overload
Important information buried
Incorrect retrieval ranking
Prompt not instructing the model to use documents
23. You have a 500-page legal document. How would you analyze it?

Answer:

Do not directly send the entire document.

Use:

Document splitting
Embeddings
Vector database
Retrieval
Context assembly
LLM reasoning
24. How would you choose between a larger context model and RAG?

Answer:

Use a larger context model when:

Document set is small
Need complete understanding
One-time analysis

Use RAG when:

Knowledge base is huge
Documents change frequently
Need scalable search
Senior/Architect-Level Questions
25. Explain context engineering.

Expected answer:

Context engineering is the discipline of designing the optimal information provided to an LLM.

It includes:

What information to include
What information to remove
How to order information
How to retrieve information
How to compress information

The goal is:

Maximum useful information
with minimum tokens
26. How would you monitor context window usage in production?

Track:

Input tokens
Output tokens
Context utilization %
Retrieval size
Average conversation length
Truncation frequency
Latency
Cost

Example metric:

Context Usage:

45K / 128K tokens

=35%
Quick Interview Cheat Sheet
Question	Key Concept
What is context window?	Maximum tokens model can process
Memory vs context?	Temporary vs persistent
How to handle long chats?	Summaries + retrieval
How to reduce tokens?	Compression + RAG
Bigger context always better?	No
Context overflow solution?	Truncate/summarize
RAG purpose?	Bring relevant knowledge into context
Token measurement?	Tokenizers
Production scaling?	Memory + retrieval architecture