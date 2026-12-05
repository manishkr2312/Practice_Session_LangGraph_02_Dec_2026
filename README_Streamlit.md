# AI Candidate Screening — Streamlit

A Streamlit interface for the LangGraph HR candidate-screening workflow.

## 1. Install dependencies

```bash
python -m venv .venv
# Windows:
.venv\Scripts\activate
# macOS/Linux:
source .venv/bin/activate

pip install -r requirements.txt
```

## 2. Configure the OpenAI API key

For local development, create `.streamlit/secrets.toml`:

```toml
OPENAI_API_KEY = "your-openai-api-key"
```

Alternatively, set the `OPENAI_API_KEY` environment variable.

Do not commit your API key or `secrets.toml` to source control.

## 3. Run locally

```bash
streamlit run main.py
```

## 4. Deploy on Streamlit Community Cloud

1. Push `main.py` and `requirements.txt` to a GitHub repository.
2. In Streamlit Community Cloud, create an app and select `main.py` as the entry point.
3. Add `OPENAI_API_KEY` under the app's **Secrets** settings.
4. Deploy.

## Workflow behavior

- The experience categorization node returns Entry-level, Mid-level, or Senior-level.
- The skill assessment node evaluates the candidate for a Python Developer role.
- A Match routes to HR interview.
- A Senior-level candidate with No Match routes to recruiter review.
- Other No Match candidates are rejected.

This is a screening prototype. Recruiters should review AI outputs and make employment decisions using appropriate, job-related criteria.
