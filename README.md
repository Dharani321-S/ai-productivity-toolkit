# AI Productivity Toolkit

A collection of reusable prompt templates and workflows for common AI-assisted tasks — summarization, email drafting, resume writing, and coding/research assistance.

Built as part of Day 6–10: **Prompt Engineering & AI Productivity**.

## What's Inside

| Folder/File | Purpose |
|---|---|
| `templates/summarization.md` | Prompt templates for summarizing text, articles, and meeting notes |
| `templates/email.md` | Prompt templates for drafting, replying to, and improving emails |
| `templates/resume.md` | Prompt templates for resume bullet points, tailoring, and cover letters |
| `templates/coding_research.md` | Prompt templates for code review, debugging, and research assistance |
| `templates/structured_output.md` | Templates for getting structured (JSON) outputs from prompts |
| `evaluation_report.md` | Notes and a simple framework for testing/evaluating prompt quality |

## How to Use

1. Pick the template that matches your task.
2. Copy the prompt, filling in the `{{placeholders}}` with your actual content.
3. Paste it into your LLM of choice (Claude, ChatGPT, Gemini, etc.).
4. Iterate — tweak instructions, constraints, or examples if the output isn't quite right.

## Prompting Principles Used Throughout

- **Zero-shot vs few-shot**: zero-shot gives just an instruction; few-shot includes 1+ examples of the desired input/output to guide style and format.
- **Role**: telling the model who it should "act as" (e.g., "You are a technical editor") to shape tone and focus.
- **Context**: relevant background info the model needs to do the task well.
- **Instructions**: the specific, unambiguous action to perform.
- **Constraints**: limits on length, format, tone, or scope (e.g., "under 100 words", "respond only in JSON").

## License

MIT — free to use and adapt.
