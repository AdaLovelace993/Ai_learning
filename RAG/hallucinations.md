1. What is an AI hallucination?

Answer:
An AI hallucination occurs when a model generates information that is incorrect, fabricated, or unsupported by evidence while presenting it as if it were true. This happens because large language models predict likely text rather than verify facts.

2. Why do AI models hallucinate?

Answer:
AI models hallucinate due to several reasons:

Insufficient or ambiguous input.
Missing knowledge or outdated information.
Limitations of the training data.
The probabilistic nature of language generation.
Long reasoning chains that compound errors.

3. Give an example of an AI hallucination.

Answer:
If asked to cite research papers on a topic, the model might generate paper titles, author names, and journal details that sound plausible but do not actually exist. This is a hallucination.

4. What are the risks of AI hallucinations?

Answer:

Incorrect business decisions
Misinformation
Loss of user trust
Legal and compliance issues
Incorrect medical or financial advice
Poor customer experience

5. How can hallucinations be reduced?

Answer:
Several techniques help reduce hallucinations:

Retrieval-Augmented Generation (RAG)
Better prompt engineering
Fine-tuning with domain-specific data
Grounding responses in trusted knowledge bases
Using lower temperature values for more deterministic outputs
Human review for critical applications
Asking the model to cite sources when appropriate

6. What is RAG, and how does it reduce hallucinations?

Answer:
Retrieval-Augmented Generation (RAG) retrieves relevant information from external documents or databases before generating a response. The model bases its answer on retrieved content instead of relying only on its internal knowledge, making responses more accurate and reducing hallucinations.

7. How does prompt engineering help?

Answer:
Good prompts provide clear instructions and context. Examples include:

"Answer only using the provided document."
"If the information is unavailable, say 'I don't know.'"
"Cite the source used for each answer."

These instructions reduce the likelihood of unsupported claims.

8. What is the role of temperature in hallucinations?

Answer:
Temperature controls randomness in generation.

Low temperature (0–0.3): More consistent, factual responses with fewer hallucinations.
High temperature (0.7–1.0): More creative responses but a higher risk of hallucinations.

9. Can hallucinations be completely eliminated?

Answer:
No. They can be significantly reduced but not completely eliminated. The best approach combines retrieval, prompt engineering, model improvements, and validation mechanisms.

10. How would you evaluate hallucinations?

Answer:
Evaluation methods include:

Comparing outputs against trusted ground truth.
Measuring factual accuracy.
Human evaluation.
Automated fact-checking.
Domain-specific benchmarks.
Best methods to improve (reduce) hallucinations
Method	                                                        Benefit
Retrieval-Augmented Generation (RAG)	Retrieves current, relevant information before generating answers.
Prompt engineering	                    Encourages the model to stay within provided context.
Fine-tuning	                            Improves performance on specific domains and tasks.
Grounding	                            Bases answers on trusted documents or databases.
Lower temperature	                    Reduces randomness and unsupported claims.
Human-in-the-loop	                    Adds expert review for high-risk use cases.
Output validation	                    Uses fact-checking or rule-based verification.
Better context	                        Provides enough relevant information in the prompt.
Smaller response scope	                Asking focused questions reduces opportunities for hallucination.
Citation requirements	                Encourages traceable, evidence-based answers.


Interview Tip (2-minute answer)

"AI hallucination is when an AI model generates false or fabricated information while presenting it confidently. This occurs because language models predict likely text rather than verify facts. Hallucinations can be reduced through techniques like Retrieval-Augmented Generation (RAG), prompt engineering, grounding responses in trusted data, fine-tuning, lowering the temperature setting, and validating outputs with human review or automated fact-checking. While hallucinations cannot be completely eliminated, combining these approaches can significantly improve reliability.