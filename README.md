# VivaBot · Project viva practice

[Open VivaBot](https://vivabot-yn83.onrender.com/) · [Sample report](#sample-report) · [Local setup](#run-locally) · [REST API](#rest-api) · [Tests](#run-checks-and-tests)

VivaBot turns a student’s project report into a practice oral exam. Answer questions one at a time, read feedback and revisit past attempts to see which explanations need work.

**Python · Django REST Framework · SQLite or PostgreSQL · Gemini**  
This repository is a fork of [Aahana Singh’s VivaBot](https://github.com/aahanasingh819-collab/VivaBot).

## Sample report

Try [this fictional report](examples/campus-library.txt) instead of uploading coursework. Download the raw file or save its text as `campus-library.txt`. The hosted service may take a minute to wake up.

1. [Open VivaBot](https://vivabot-yn83.onrender.com/) and choose **Get started**. Sign in if you already have an account.
2. Add a project named **Campus Library**. Describe it as a reservation system for shared books. Enter **Python, Django, PostgreSQL** and upload the TXT file.
3. Choose a difficulty and start a viva. Can you explain why checking availability before saving a reservation is risky when two students click at once?
4. Finish the session and open **History**. Compare your answers with the feedback. Generated questions vary between runs.

**Before uploading anything**, remember that the app stores extracted text. During a viva it sends the project details and a bounded excerpt to Gemini. Evaluation also sends the answer. Use fictional material without personal data, private code or credentials.

## Inside the backend

| Step | Code to inspect |
| --- | --- |
| Upload | [Document parser](projects/services/document_parser.py) reads UTF-8 TXT, text-based PDF or DOCX. [Validation](projects/validators.py) limits the upload to 10 MB. |
| Practice | [Gemini integration](viva/services/gemini_service.py) limits report context to 28,000 characters and validates a set of 8–12 questions. |
| Review | [Session service](viva/services/viva_service.py) saves answers and evaluations. [API tests](api/tests.py) cover repeat submissions and access by other accounts. |

## Run locally

Use Git and Python 3.12, as in [CI](.github/workflows/django.yml). Pick one platform in a fresh shell. Leave `DATABASE_URL` unset for SQLite. No API key is needed to run the tests.

#### Windows PowerShell

```powershell
git clone https://github.com/chaturvedichitransh27/VivaBot.git
cd VivaBot
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
```

#### macOS or Linux

```bash
git clone https://github.com/chaturvedichitransh27/VivaBot.git
cd VivaBot
python3.12 -m venv .venv
source .venv/bin/activate
```

#### Both platforms

```sh
python -m pip install -r requirements.txt
python -c "from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())"
```

Create a local `.env` next to `manage.py` using [the example](.env.example). Preserve any existing file. Use the generated value for `SESSION_SECRET`, set `DJANGO_DEBUG=true` for local work and leave `GOOGLE_API_KEY` empty for tests. To generate real questions or evaluate answers, supply a valid Gemini key and restart Django. Keep the file private.

```sh
python manage.py check
python manage.py migrate
python manage.py runserver 127.0.0.1:8000
```

Open [VivaBot locally](http://127.0.0.1:8000/) and register a student account. No superuser is required. Uploads go into the ignored `media/` directory.

## Run checks and tests

Stop the server with Ctrl+C. To verify a complete session without a live model, run the first command. The second command runs the full suite.

```sh
python manage.py test api.tests.VivaFlowTests.test_full_viva_flow_saves_questions_answers_and_final_result
python manage.py test
```

The tests mock model responses. For a scanned PDF with no readable text, export a text-based version or use UTF-8 TXT. For a missing-key error, check the backend environment and restart Django.

## Student workflow

1. Create an account and sign in.
2. Add a project description, technologies, and a PDF, TXT, or DOCX report (up to 10 MB).
3. Generate a viva at the desired difficulty.
4. Answer questions one at a time and review the AI-generated evaluation.
5. Finish the viva to save an overall score and question-by-question feedback.
6. Revisit sessions from Dashboard, Project details, or History.

Report uploads are text-extracted on the server and private to the owning account. Uploaded files are not served from a public media URL; report downloads go through an authenticated, owner-checked view. The extracted text is stored with the project and bounded before being sent to Gemini.

## REST API

The API uses Django session authentication and CSRF protection. Private routes require a signed-in user and scope project, viva, and question queries to that user's records.

- `GET /vivabot-api/projects/`
- `POST /vivabot-api/projects/`
- `GET /vivabot-api/projects/<id>/`
- `PATCH /vivabot-api/projects/<id>/`
- `DELETE /vivabot-api/projects/<id>/`
- `POST /vivabot-api/projects/<id>/vivas/` — generate and save a new report-specific viva
- `GET /vivabot-api/vivas/`
- `GET /vivabot-api/vivas/<id>/`
- `GET /vivabot-api/vivas/<id>/result/` — completed sessions only
- `POST /vivabot-api/questions/<id>/answer/`

Project creation expects multipart form data with `title`, `description`, and `report_file`. The `technologies_used` field is optional. Answer submission expects JSON such as `{"answer_text":"..."}`.

## Configuration and security

- Replit uses the `SESSION_SECRET` and `GOOGLE_API_KEY` secrets for Django signing and Gemini access.
- Local development can use `.env`. Use `.env.example` as a variable-name reference only.
- `DJANGO_DEBUG` defaults to `false`. Set it to `true` only for local development.
- Production hosts can be specified through `ALLOWED_HOSTS`. Replit host environment values are also recognized.
- [Gemini settings](config/settings.py) read `GOOGLE_API_KEY`, `GEMINI_MODEL` and `GEMINI_FALLBACK_MODEL` on the server.
- If the Gemini key is missing or a response is invalid, VivaBot displays a controlled error and does not save partial questions or evaluations.
