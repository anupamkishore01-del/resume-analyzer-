# Resume Analyzer AI

A Streamlit app that extracts text from a PDF resume and uses Google Gemini
to score it and suggest improvements (strengths, weaknesses, missing
keywords, suggestions, and matching job roles).

## Privacy

The text extracted from an uploaded resume is sent to **Google Gemini** for
analysis. Only upload a resume you have permission to share, and avoid
including sensitive personal data. Review Google's data-use terms for the
Gemini API before using this with real resumes.

## Setup

```bash
python3 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env             # then edit .env and add your Gemini API key
streamlit run app.py
```

Get a Gemini API key from Google AI Studio, and put it in `.env`:

```
GEMINI_API_KEY=your-key-here
```

## Security notes

- **Never commit `.env`** (or any real API key). `.gitignore` excludes `.env`
  and `.env.*` (except the placeholder `.env.example`).
- If a key is ever exposed — committed to git, pasted into a log, or shared —
  **revoke/rotate it immediately** in Google AI Studio / Google Cloud Console
  and check the key's usage logs. Deleting it from the repo is not enough:
  git history retains it.
- The API key is sent to Gemini in the `x-goog-api-key` header, never in the
  URL, and error details are logged server-side rather than shown in the UI.
- Uploads are limited to 10 MB, must be real PDFs (magic-byte check), at most
  20 pages, and at most 50,000 characters of extracted text are sent for
  analysis. LLM output is validated and HTML-escaped before rendering.
- The app includes a simple per-session analysis cap and cooldown as a guard
  against accidental quota burn. That is **not** a substitute for real
  authentication, server-side rate limiting, and an API spend cap, all of
  which are required before hosting this app publicly.
