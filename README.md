# Coding Quiz

AI-generated coding quizzes in JavaScript, Python or C++: multiple choice, fill-in-the-code and drag-to-order questions on any topic and difficulty.

**Live demo:** https://ngyuhang.com/coding-quiz/

## How it works

- **Answers never reach the browser.** Each generated question is split into a public part (question and options) and a private part (answer, explanation, hint) kept on the server, so the quiz can't be cheated from dev tools.
- **Hints on request:** every question has one hint, generated with the question and only revealed (and recorded) when asked for.
- **Explanations after answering:** checking an answer returns the correct answer and why.
- **End-of-quiz review:** score, hints used, results by topic and question type, and the weak areas to practise next, computed without another model call.

## Keys

`DEEPSEEK_API_KEY` for question generation.

## Run locally

```bash
# API
cd backend
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
export DEEPSEEK_API_KEY=...   # plus the optional keys listed above
CORS_ORIGINS=http://localhost:5173 uvicorn app:app --port 7860

# Frontend (second terminal)
cd frontend
python -m http.server 5173
```

Open http://localhost:5173. The page calls the API at `http://localhost:7860` by default; add `?api=<url>` to point it elsewhere.

## Tests

```bash
cd backend
pip install -r requirements-dev.txt 2>/dev/null || pip install pytest httpx
pytest
```

All model calls are mocked in the tests, so they run offline and cost nothing.

See [`backend/README.md`](backend/README.md) for every endpoint and environment variable.

## Known limitations

- Answers are checked by normalised exact match, so an equivalent but differently written answer can be marked wrong.

## Project layout

- `backend/`: FastAPI service (the same code that runs the live demo)
- `frontend/`: static page (HTML, CSS, JavaScript)

## License

MIT
