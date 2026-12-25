# Original code (reconstructed example)

**This is not presented as my original work.**

`match_score` should return the percentage of job keywords found in a resume.

> **Note:** this file is a reconstruction. The original was not in the ZIP I worked from, so it was rebuilt from the description in [prompt 3](../1-prompt-templates/prompt3.md) and checked against the results quoted there (30.0, 0.0 and 40.0). **[TO CONFIRM]** replace it with your own original if you have it, and record which AI tool generated it.

```python
def match_score(resume, job):
    resume_words = resume.split(" ")
    job_words = job.split(" ")
    matched = 0
    for word in job_words:
        if word in resume_words:
            matched += 1
    return matched / len(job_words) * 100
```

```python
resume = "Python developer with FastAPI and React experience. Built REST APIs."
job    = "Looking for a Python developer: FastAPI, React, Docker, REST APIs."
```

Actual result: **30.0**. Expected: above 80.
