# Bug-fixing walkthrough

## The bug
[The original function](original-code.md) returned 30.0 for a resume that covers most of the job.

## How it was identified
The result was far below the expected value. The code, input, expected result and actual result were given to the AI ([prompt 3](../1-prompt-templates/prompt3.md)), which traced the words one by one. The results were then checked by running the code.

## Why it failed
1. `split(" ")` leaves punctuation on words, so `FastAPI,` does not equal `FastAPI`.
2. Filler words such as "Looking", "for" and "a" count as job keywords.
3. The comparison is case-sensitive.
4. `split(" ")` mishandles newlines, tabs and repeated spaces.

## How the fix works
[The improved function](improved-code.md) lower-cases both texts, extracts words with a regular expression (keeping `+` and `#`), removes filler words and compares sets.

## Test cases and actual results
Run with Python 3.12 on 24 December 2026.

| Test case | Expected | Original | Improved |
|---|---|---|---|
| Worked example | above 80 | 30.0 | 85.71 |
| Punctuation and case | 100 | 0.0 | 100.0 |
| Filler words | 100 | 40.0 | 100.0 |
| Empty job text | 0 | 0.0 | 0.0 |
| No overlap | 0 | 0.0 | 0.0 |
| Limitation: Node.js vs JS | 0 | 0.0 | 50.0 |

The last case still fails: `Node.js` is split into `node` and `js`, so a resume that only says "js" gets partial credit.

## What I learned
Always give the AI the exact input, the expected result, and the actual result—and actually run the fix yourself to verify it. In prompt 3, the weaker prompt's fix still scored only 60.0.
