# AI-27 – Used Car Price Insight Assistant

A Streamlit app that estimates the resale price of a used car, explains what drives it, and helps a buyer or seller decide what to do next.

> Estimates are based on Indian listings with model years up to 2019. They illustrate the method and are **not current market prices**.

**Coursework evidence:** [evidence folder](evidence/README.md)

From the repository root: `pip install -r 4-ai-mini-project/Used-Car-Price-Insight-Assistant/requirements.txt`, then `streamlit run 4-ai-mini-project/Used-Car-Price-Insight-Assistant/app.py`.

## Problem statement

Buyers and sellers of used cars often cannot tell whether an asking price is fair. Price depends on several things at once (age, usage, fuel, transmission, ownership, city), which is hard to judge by hand.

## Objectives

- Predict a used-car price from details a normal owner knows.
- Show a range, not just one number, and explain the main factors.
- Give practical buyer and seller advice.
- Offer an optional conversational AI assistant that works with more than one provider.
- Keep prediction fully usable without any AI service.

## Features

- Inputs: brand, model, year, kilometres, fuel, transmission, owner number, city, optional asking price
- Estimated price and likely range
- What-if explanation of price factors
- Asking-price verdict (below, within or above the estimated range)
- Buyer and seller recommendations (rule-based)
- Market insights for the selected model
- AI chat grounded in the app's figures
- Input validation, low-data warnings and readable error messages

## Technologies

Python 3.10+, Streamlit, Pandas, NumPy, Scikit-learn, Requests, python-dotenv, pytest. Gemini API or an OpenAI-compatible endpoint for chat.

## Architecture

```
app.py                  Streamlit screens
src/data.py             load and clean the dataset
src/model.py            regression, evaluation (no AI imports)
src/validation.py       input checks
src/insights.py         price factors, comparisons, advice (no AI)
src/ai/providers.py     one adapter per AI API, chosen by environment variables
src/ai/assistant.py     system prompt and grounding
tests/                  pytest
data/                   dataset and its notes
```

```
inputs -> validation -> ML model -> estimate, factors, advice
                                         |
                                         v (facts, optional)
                            assistant -> provider -> Gemini / OpenAI-compatible
```

## Dataset

6,019 Indian listings with a city column; 6,015 rows after cleaning. Source, licence status and cleaning are described in [data/README.md](data/README.md).

## Machine learning method

1. Target: `log(1 + price)`, because prices are strongly skewed.
2. Features: brand, model, city, fuel, transmission and owner (one-hot), plus year and kilometres.
3. 80/20 train and test split with a fixed seed.
4. Ridge regression and random forest compared by 5-fold cross-validation on the training part.
5. The winner is tested once on the held-out 20%.

| Cross-validated MAE (training part) | ₹ lakh |
|---|---|
| Ridge regression | 5.56 |
| **Random forest (selected)** | **2.07** |

| Hold-out test (1,203 listings) | Value |
|---|---|
| Mean absolute error | ₹ 1.80 lakh |
| Median error | 12.3% |
| R² | 0.84 |

The "likely range" uses the 80th percentile of the hold-out log error. Price factors are what-if runs: one input is changed to the typical value for that model and the difference is shown. They describe the model's behaviour, not cause and effect.

## Installation

From this folder:

**Windows**
```bat
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

**Mac / Linux**
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Run

```bash
streamlit run app.py
```

Open <http://localhost:8501>. The first load trains the model, which can take several seconds. No API key is needed.

## AI providers (optional)

Copy `.env.example` to `.env`, fill in one option, and restart. Environment variables work too. Never commit `.env`.

### Gemini

```
AI_PROVIDER=gemini
GEMINI_API_KEY=your-key
GEMINI_MODEL=gemini-3.8-flash
```

Keys are created at <https://aistudio.google.com/apikey>.

### Stand-in AI for evaluators (OpenAI-compatible)

```
AI_PROVIDER=openai_compatible
AI_BASE_URL=https://your-endpoint.example/v1
AI_MODEL=your-model-name
AI_API_KEY=your-key        # leave empty if none is needed
```

The app sends `POST {AI_BASE_URL}/chat/completions` with `Authorization: Bearer {AI_API_KEY}` and:

```json
{"model": "...", "messages": [{"role": "system", "content": "..."}, {"role": "user", "content": "..."}]}
```

It reads the answer from `choices[0].message.content`. Streaming is not used and redirects are not followed. `OPENAI_BASE_URL`, `OPENAI_MODEL` and `OPENAI_API_KEY` are also accepted; the OpenAI key is only used with the OpenAI base URL variable.

**This has not been tested against the T.I.M.E. stand-in AI**, whose interface I do not have. If it is not OpenAI-compatible, please share:

1. Endpoint URL and HTTP method
2. Authentication method and header name
3. A sample request body
4. A sample success response and error response
5. How the tester passes these settings to the app

A new format needs one adapter class in `src/ai/providers.py`.

### Without credentials

The assistant tab says that AI is not configured and the chat box is disabled. No canned text is shown as an AI answer. If a configured service fails, the app shows the error and keeps the estimate.

## Screenshots

Taken from the running app, without any AI key.

| Estimate | Market insights |
|---|---|
| ![Estimate](screenshots/01-estimate.png) | ![Insights](screenshots/02-insights.png) |
| **AI assistant without credentials** | **Model details** |
| ![Assistant](screenshots/03-assistant-unconfigured.png) | ![Model](screenshots/04-model.png) |

## Testing

```bash
pip install -r requirements-dev.txt
pytest -v -rs --cov=src --cov=app --cov-report=term-missing
```

The current code has **not yet been run under pytest**. See [evidence/testing.md](evidence/testing.md) for what was checked. The request-format tests use a local mock server, not a real AI service.

To include the live Gemini test, set `RUN_LIVE_GEMINI` to your key in your terminal first.

## Limitations

- Data stops at model year 2019, so newer cars cannot be estimated.
- Condition, accidents, service history, variant, engine size and colour are not considered. Different variants of one model can differ a lot.
- Rare models, Electric and LPG cars have very little data.
- The model can be far off for luxury cars in rupee terms.
- AI answers can be wrong even when grounded. Your question and the car details are sent to the provider you configure.

## Future enhancements

- Newer, clearly licensed data
- Variant and engine inputs
- An adapter for the evaluator's stand-in AI once its interface is known
- Public deployment (for example, Streamlit Community Cloud with keys stored as secrets)
