# Improved code

Copied from the AI output to the improved prompt in [prompt 3](../1-prompt-templates/prompt3.md) (Claude Haiku).

```python
import re

# Common filler words that are not skills. Extend this list as needed.
STOPWORDS = {
    "a", "an", "and", "are", "be", "for", "in", "is", "of", "on",
    "or", "our", "the", "to", "we", "will", "with", "you", "looking",
}

def tokenize(text):
    # Lowercase, then keep runs of letters, digits, "+" and "#".
    # This drops ":", ",", "." and whitespace, and keeps "c++" and "c#".
    return set(re.findall(r"[a-z0-9+#]+", text.lower()))

def match_score(resume, job):
    resume_words = tokenize(resume)
    job_keywords = tokenize(job) - STOPWORDS  # unique keywords only
    if not job_keywords:
        return 0.0
    matched = job_keywords & resume_words
    return len(matched) / len(job_keywords) * 100
```

Result on the worked example: **85.71**.
