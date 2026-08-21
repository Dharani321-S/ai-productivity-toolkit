# Prompt Evaluation Report

A simple framework for testing and evaluating prompt quality when building/reusing templates.

## Evaluation Criteria

| Criteria | What to check |
|---|---|
| **Accuracy** | Is the output factually correct / does it follow the source text? |
| **Relevance** | Does it actually answer what was asked? |
| **Format compliance** | Did it follow the requested format (JSON, bullet points, word limit)? |
| **Consistency** | Does re-running the same prompt give similar quality output? |
| **Efficiency** | Is the prompt as short as possible while still getting good results? |

## Sample Testing Log

| Template | Test Input | Output Quality (1-5) | Notes |
|---|---|---|---|
| Summarization – Quick Summary | News article on AI regulation | 5 | Accurate, concise |
| Email – Reply to Email | Client asking for a deadline extension | 4 | Slightly too formal, adjusted tone constraint |
| Structured Output – JSON Extraction | Meeting notes | 5 | Clean JSON, no extra text |
| Coding – Code Review | Python function with a bug | 4 | Found bug, minor false positive on style issue |

## Iteration Notes

- Adding explicit word/sentence limits improved consistency across all templates.
- Adding "return ONLY JSON, no explanation" nearly eliminated extra commentary in structured output tasks.
- Few-shot examples (1 example) noticeably improved format-following for the meeting notes summarizer.
- Being explicit about tone (e.g., "polite but direct") reduced overly generic-sounding outputs in emails.

## Key Takeaway

Small, specific constraints (format, length, tone, "no extra text") consistently improve reliability more than making the core instruction longer or more elaborate.
