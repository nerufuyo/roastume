<img src=".github/banner.jpg" alt="RoastUme: a CV with friendly notes in red pen, and its title corrected from Resume to RoastUme" width="100%">

# RoastUme

> Your CV has more buzzwords than a startup pitch deck!

Upload your CV as a PDF and get a review from a critic that is told to be "casual and friendly, not mean or harsh". The text of your CV goes to DeepSeek, which writes the roast and a score out of 10. You read it on the page, or download it as a text file.

- Drag and drop, PDF only, up to 10 MB
- The PDF needs real text in it, because PyPDF2 can't read a scan
- The review runs in the background. The page checks for it every 2 seconds, for up to 2 minutes
- Reviews are kept in memory only and are gone when the server restarts

## Firing it up

Python, Node.js and a DeepSeek API key. The backend:

```sh
cd backend
pip install -r requirements.txt
cp .env.example .env
uvicorn app.main:app --reload --port 8000
```

And the page, in a second terminal, on http://localhost:5173:

```sh
cd frontend
npm install
cp .env.example .env
npm run dev
```

Two things to fix first:

- `CORS_ORIGINS` in the backend `.env` has to be a JSON list. The comma separated example does not parse. Use `CORS_ORIGINS=["http://localhost:5173"]`
- Tailwind is version 4, but `postcss.config.js` is still written for version 3

`docker-compose.yml` runs both with the page on port 80, and has the same `CORS_ORIGINS` problem.

## Who writes what

Part of the result page is still sample text:

| On the result page | Where it comes from |
|---|---|
| Overall Recommendation | DeepSeek, first 500 characters |
| Overall Score | DeepSeek's reply, or 7 if no score is found in it |
| Section scores | Worked out from the overall score. Contact Information is fixed at 8 |
| Section feedback, strengths, improvements, the joke | Fixed text in `deepseek_service.py` |

## Settings and routes

- Backend: `DEEPSEEK_API_KEY` (required), `DEEPSEEK_BASE_URL`, `CORS_ORIGINS`, `UPLOAD_DIR`. `MAX_FILE_SIZE` is read, but the limit is fixed at 10 MB in the code
- Frontend: `VITE_API_BASE_URL`
- `POST /api/upload` takes the PDF as `file` and returns a `review_id`. `GET /api/review/{review_id}` returns the status, then the review. `GET /api/health` and `/docs` are there too

React and TypeScript in front, FastAPI behind. The top level `src/` folder is generated filler code that the app does not use.

MIT License - feel free to use this project for your own purposes.
