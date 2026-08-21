# Summarization Prompt Templates

## 1. Quick Summary (Zero-shot)
```
Summarize the following text in {{3 sentences / 100 words}}, focusing on the main argument and key conclusions:

{{paste text here}}
```

## 2. Structured Summary
```
Summarize the following article. Return the summary as:
- Main point (1 sentence)
- Key supporting details (3 bullet points)
- Any notable data/statistics mentioned

Text:
{{paste text here}}
```

## 3. Meeting Notes Summary (Few-shot)
```
You are an assistant that summarizes meeting transcripts into action items.

Example:
Transcript: "We discussed the Q3 budget. Sarah will send the revised numbers by Friday. John needs approval from finance before proceeding."
Summary:
- Action: Sarah to send revised Q3 budget numbers (Due: Friday)
- Action: John to get finance approval before proceeding

Now summarize this transcript in the same format:
{{paste transcript here}}
```

## 4. Constraint-heavy Summary (for executives/busy readers)
```
Summarize the following in exactly 2 sentences. No jargon. Assume the reader has 10 seconds.

{{paste text here}}
```
