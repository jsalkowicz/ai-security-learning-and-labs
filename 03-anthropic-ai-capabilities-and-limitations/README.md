# Anthropic AI Capabilities and Limitations

**Status:** Complete  
**Platform:** Anthropic / Claude Academy  
**Course:** AI Capabilities and Limitations  
**Completed:** December 1, 2026  
**Type:** Guided training / learning checkpoint

## Overview

I completed Claude Academy's **AI Capabilities and Limitations** course as part of my AI security engineering and analysis learning track.

This is guided training, not an original software project. I am documenting it here because understanding where generative AI is strong, where it breaks down, and why those failures happen is important before moving into deeper AI security work.

The course focused on four core properties of generative AI:

- **Next Token Prediction**
- **Knowledge**
- **Working Memory**
- **Steerability**

A major theme was that each property exists on a continuum. The same thing that gives a model useful capabilities can also create limitations depending on the task.

## Next Token Prediction

Large language models generate responses by predicting what token should come next based on the context they have been given.

This helped reinforce an important point for me: a response can sound polished and confident without actually being correct.

That means fluency should not be treated as proof of accuracy. Important outputs still need validation, especially when the model is working with unfamiliar, niche, recent, or high-impact information.

## Knowledge

The course covered how model knowledge depends on training coverage and is not the same thing as having live access to current information.

A model can be strong on common topics while being weaker on information that is recent, rare, specialized, or poorly represented in its training data.

When the model does not have enough reliable knowledge for a task, the better approach may be to provide trusted source material or use retrieval, web search, or another tool rather than expecting the model to know the answer on its own.

## Working Memory

The context window acts as the model's working memory for the current interaction.

The model can only work with the information available within that context, and long or complex inputs can make it harder for important details to receive enough attention.

Useful strategies covered in the course included:

- putting important information where it is easy for the model to find
- breaking large tasks into smaller pieces
- re-supplying critical information when needed
- not assuming the model remembers information that is outside the current context

## Steerability

Steerability is about how reliably a model follows instructions.

Clear, concrete, and verifiable instructions are generally easier to follow than vague requests or long chains of requirements.

The course also showed that instruction-following is not perfect. Models can drift from the original request, follow the wording instead of the real intent, or lose track of requirements as a task becomes more complicated.

## Notes I Want to Remember

A few ideas from this course that I want to carry into later AI security work:

1. A confident answer is not automatically a correct answer.
2. Model knowledge and model context are two different things.
3. A large context window does not mean every detail will receive equal attention.
4. Better prompting can improve reliability, but it does not remove model limitations.
5. When an output fails, it is more useful to identify *why* it failed than to simply retry the same prompt.
6. Trust in AI should be calibrated to the task rather than treated as all-or-nothing.

## Why This Matters for AI Security

These concepts connect directly to areas I will be working on later in this learning track.

| Course Concept | AI Security Connection |
| --- | --- |
| Next Token Prediction | Hallucination risk, output validation, unsafe generated content |
| Knowledge | Trusted data sources, retrieval, grounding, tool use |
| Working Memory | Context management, sensitive data exposure, prompt/context attacks |
| Steerability | Prompt injection, instruction conflicts, control boundaries |
| Calibrated Trust | Human review, validation, risk-based use of AI outputs |

Understanding these limitations gives me a better foundation for evaluating AI behavior instead of treating unexpected model output as random.

## Course Structure

Claude Academy lists the course as 13 lessons, 1 quiz, and approximately 3.5 hours.

[Official course page](https://academy.claude.com/courses/ai-capabilities-and-limitations)

## Evidence

The course completion badge was issued by Claude Academy on **December 1, 2026**.

[Verify the completion badge through Claude Academy](https://academy.claude.com/verify/499df3c1c966d9f679c3e4d3ae78132f)

## Next Step

My next planned foundational course is:

**Google Generative AI Fundamentals**

After the foundation work, I will continue into more technical AI security topics including APIs, threat modeling, prompt injection, RAG security, agent security, red teaming, cloud AI security, and detection.
