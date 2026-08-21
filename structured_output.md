# Structured Output (JSON) Prompt Templates

## 1. Basic JSON Extraction
```
Extract the following fields from the text below and return ONLY valid JSON, no extra text:
{
  "name": "",
  "date": "",
  "summary": ""
}

Text:
{{paste text here}}
```

## 2. Classification with Structured Output
```
Classify the following text into one of these categories: {{category1, category2, category3}}.
Return ONLY JSON in this exact format:
{
  "category": "",
  "confidence": "high | medium | low",
  "reason": ""
}

Text:
{{paste text here}}
```

## 3. List Extraction
```
Extract all {{action items / key dates / names}} mentioned in the text below.
Return ONLY a JSON array of strings, no extra commentary.

Text:
{{paste text here}}
```

## Tips for reliable structured output
- Always say "return ONLY JSON" or "no explanation, just JSON" — models often add commentary otherwise.
- Show the exact schema/shape you want.
- For strict validation, parse the response with `json.loads()` (Python) and wrap in try/except.
- Lower temperature (if available) improves consistency for structured tasks.
