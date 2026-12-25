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

## My own experience
- **What did I personally implement or change?** I set up the GitHub repository (`Praveen-27-ap/                        Used-Car-Price-Insight-Assistant`), deployed the Streamlit app on Streamlit Community Cloud, configured Gemini API secrets (`AI_PROVIDER`, `GEMINI_API_KEY`, and `GEMINI_MODEL`), and added a GitHub Actions workflow (`.github/workflows/tests.yml`) to run `pytest` with coverage on Ubuntu.
- **What difficulty did I face, and how did I deal with it?** Windows 11 Smart App Control blocked `scikit-learn` DLLs locally (`ImportError: DLL load failed while importing _base`), preventing local test execution. On the live app, `gemini-3.8-flash` and `gemini-helium` also hit intermittent HTTP 503 and timeout errors on the free tier. I solved the testing block by running the full `pytest` suite in GitHub Actions on Linux, and resolved the API issues by switching `GEMINI_MODEL` in Streamlit Secrets to a responsive lighter model.
- **What did I check myself, and what surprised me?** I verified the deployed app live with both valid car queries and invalid inputs, checked the live Gemini response against the estimate, and reviewed the full `pytest` output and coverage report in GitHub Actions. I was surprised that even a valid API key can return HTTP 503 or timeouts purely due to free-tier model capacity limits, and that switching the model name fixed it immediately.
- **What did I learn, and what did I change after testing?** I learned to isolate platform-specific environment issues using CI/CD (GitHub Actions) instead of disabling OS security, and to make AI model names configurable via environment variables/secrets so they can be swapped without editing source code.
