# Context Window: A context window is the maximum amount of information an AI model can consider at one time.

Think of it like the model's working memory.

It can include:
* Your current prompt
* Previous messages in the conversation
* Documents you provide
* Instructions
* Tool results
* Other text included in the request

* Tokens, not words
Context windows are generally measured in tokens, rather than words.

# Temperature: Temperature controls how much randomness or variation an AI model uses when generating an answer.

* A useful simplified idea is:

    Lower temperature → more predictable
    Higher temperature → more varied

    For tasks where consistency and precision matter, lower randomness is often desirable.

* Examples:
    Data extraction
    Classification
    Structured outputs
    Following strict formats
    Repetitive business workflows

# Prompt Engineering Example

Suppose you're building an AI customer-support system.

    Large context
    +
    Low/controlled randomness
    +
    Clear instructions
    +
    Structured output