# Reflection

*Draft based on the work in this repository. Lines marked **[TO CONFIRM]** need my own experience.*

## What AI did well
When the prompt gave a role, context and a clear format, the answers were much closer to what was asked. The [five prompts](1-prompt-templates/) show this.

## Where AI failed
With a vague debugging prompt, the answer looked convincing but the fixed code did not meet the goal.

## One AI mistake
In [prompt 3](1-prompt-templates/prompt3.md), the first answer said its example returns 66.67. Running it gives 50.0.

## How it was identified and corrected
The code was run and compared with the claim. A prompt with the input, expected result and actual result gave a fix that scores 85.71 on the worked example.

## What I learned
An answer that sounds right still needs to be run. A model can also pass its overall tests and behave strangely on rare inputs, like the very high kilometre case in my project.

## What I will do differently
Write down the expected result before asking, test unusual inputs, and record real outputs as I go.

## Responsible AI
To me this means being honest about what was tested, saying when data is old or limited, protecting keys and personal data, and checking AI output before someone relies on it.

## My own experience (to confirm)
- **What did I personally implement or change?** [TO CONFIRM]
- **What difficulty did I face, and how did I deal with it?** [TO CONFIRM]
- **What did I check myself, and what surprised me?** [TO CONFIRM]
- **What did I learn, and what did I change after testing?** [TO CONFIRM]
