# IntelliHire

IntelliHire is an AI-powered interview and recruitment portal built with Flask. Candidates can apply for posted jobs with a PDF résumé, schedule an interview, and complete an AI-guided interview. Recruiters can post jobs and review candidate reports and scores.

## Features

- Job posting and candidate applications
- PDF résumé parsing with Gemini
- Interview scheduling and AI-generated interview questions
- Speech-to-text using the included Vosk English model
- Interview reports and scores
- PostgreSQL storage through SQLAlchemy

## Feature screenshots

These screenshots show the main portal screens. The report examples use fictional demo data.

### Home and navigation

![IntelliHire home page](docs/features/home.png)

### Apply for a job

![Job application form](docs/features/apply-for-job.png)

### Start an interview

![Candidate interview sign-in](docs/features/interview-login.png)

### AI interview with voice and text input

![AI interview session](docs/features/ai-interview-session.png)

### Post a job

![Job posting form](docs/features/post-a-job.png)

### Open job reports

![Job reports sign-in](docs/features/job-reports.png)

### Review candidate scores

![Candidate report list with fictional demo data](docs/features/candidate-report-list-demo.png)

### Read an interview report

![Interview report detail with fictional demo data](docs/features/interview-report-demo.png)

## Requirements
- Python 3.12
- PostgreSQL database (for example, Neon)
- Google Gemini API key

## Run locally

1. Create and activate a virtual environment:

   ```powershell
   py -3.12 -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```

   On macOS or Linux:

   ```bash
   python3.12 -m venv .venv
   source .venv/bin/activate
   ```

2. Install Python packages:

   ```bash
   python -m pip install -r requirements.txt
   ```

3. Create your local environment file from the example:

   ```powershell
   Copy-Item .env.example .env
   ```

   Edit `.env` and add your own values:

   ```dotenv
   DATABASE_URL=your_postgresql_connection_string
   GOOGLE_API_KEY=your_google_gemini_api_key
   SECRET_KEY=replace_with_a_long_random_secret
   ```

   Keep `.env` private. Never commit real API keys, database passwords, or secret keys. `.env.example` contains placeholders only.

4. Create the database tables once:

   ```powershell
   python -c "from app import app; from dbmodel import db; ctx=app.app_context(); ctx.push(); db.create_all(); ctx.pop()"
   ```

5. Start the server:

   ```powershell
   python app.py
   ```

6. Open <http://127.0.0.1:5000>.

## Portal pages

- `/apply` — apply for a listed job
- `/interview` — sign in and attend a scheduled interview
- `/job` — post a job
- `/reports` — view interview reports

Post a job before applying so it appears in the application form's job list.

## Configuration

The app defaults to the Gemini model `gemini-3.8-flash`. To use another model available to your Google API key, add `GEMINI_MODEL=your_model_name` to `.env`.