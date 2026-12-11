# PrivateAI Studio

Five private AI tools in one app, running 100% offline on your own machine.
Author: Mashhood Ali

Chat with your documents, ask questions of a codebase, get honest
feedback on a CV, turn a meeting transcript into notes, and keep
encrypted private notes, all in one small web app. Every bit of AI
runs through Ollama on your own machine. Nothing you upload is sent
to any cloud service.

## Screenshots

![PrivateAI Studio UI](images/ui-overview.png)

The screenshot above ships in the repo (`images/ui-overview.png`).
It was checked against a live run of the app on 11 Dec 2026
and matches the running UI exactly, including the red
"Ollama not found, start Ollama to chat" status line: the
repo image itself was captured with Ollama not running.

![PrivateAI Studio UI, live run without Ollama](screenshots/privateai-studio/privateai-ui-no-ollama.png)

![PrivateAI Studio live API proof](screenshots/privateai-studio/privateai-api-proof.png)

![PrivateAI Studio at phone width, live run](screenshots/privateai-studio/privateai-ui-no-ollama-phone.png)

The phone screenshot above was taken before the 11 Dec 2026 fix: at 390px the sidebar kept half the screen and the main panel was cut off, including the file picker button. Desktop is the usable layout.

The three images above are new captures from that live run.
The app was started with `uvicorn app.main:app` on this Linux
VM: the dashboard served at `http://127.0.0.1:8001`, the dark
sidebar shows all five modes (Documents, Codebase, Resume
Coach, Meetings, Private Notes), and `/api/health` returned
`{"ollama": false}`. Uploading a document without Ollama
returns HTTP 503: "Ollama is not reachable. Start Ollama, then
run: ollama pull nomic-embed-text". Asking with no documents
returns HTTP 400: "Upload a document first." The Private Notes
mode works without Ollama and was tested end to end: a note
was created (HTTP 200), listed by title only, opened with the
right password (HTTP 200, content returned), and refused with
the wrong password (HTTP 401, "Wrong password.").

The chat modes were run working later the same day, after
other work on the shared VM ended and RAM freed up. Ollama
0.40.21 was installed, `nomic-embed-text` (274 MB) and
`llama3.1` (4.9 GB) were pulled, and the full Documents chat
loop ran working twice, once through the API and once through
the browser UI: a test document was uploaded (1 chunk), the
question "What does the document say about PrivateAI Studio?"
was asked, and the answer came back with a citation,
"According to the context, PrivateAI Studio is a local-first
app that never sends documents to the cloud [1]", saved in
chat history.

![PrivateAI Studio UI with Ollama connected](screenshots/privateai-studio/privateai-ui-working.png)

![PrivateAI Studio real chat answer](screenshots/privateai-studio/privateai-chat-proof.png)

The first image is the live UI with the green "Ollama
connected" status and the uploaded `test-doc.txt` in the
Library. The second is the real ask transcript. The in-browser
screenshot of the answer itself did not survive: the first
attempt was cut off by a VM runtime restart, and the second
attempt's browser died taking the screenshot while the model
held most of the RAM, even though the answer itself was
generated and saved. Codebase, Resume Coach, and Meetings
modes were still not run working; only Documents chat and
Private Notes were.

## What is real, and what is not

Real: the five modes all exist as separate routers in `app/routers/`,
and each one does what it says. Documents and code are chunked,
embedded with a local model, stored in SQLite, and the top 4 most
similar chunks are handed to a local chat model with a strict
"answer only from this context" instruction. Answers stream back
token by token. Notes are encrypted with Fernet (AES) and the
password is never stored. The `/api/health` endpoint really checks
whether Ollama answers on `http://localhost:11434`.

Not real, or not the whole story: "100% offline" means no document
or question leaves your machine while the app runs, but the first
setup is not offline at all: you have to download Ollama and pull
the models (`llama3.1` for chat, `nomic-embed-text` for embeddings),
which are downloads of a few GB. The chat model can still get
things wrong; the system prompt tells it to say "I don't know based
on your documents" instead of inventing an answer, but that is a
prompt instruction, not a guarantee. The notes encryption uses a
fixed salt (`privateai-studio-notes-v1`), not a random salt per
vault, so it is weaker than the salt design in the separate
secure-vault project. The app has no login and no multi-user
protection; anyone who can reach the port can use it. It is a
personal tool, not a hosted service.

## The five modes

| Mode | What it does | Input |
|---|---|---|
| Documents | Upload a file, ask questions, get answers with source citations | PDF, TXT or Markdown |
| Codebase | Upload a zip of code, ask where things live and how they work | `.zip` of source files |
| Resume Coach | CV checked against a job description: matches, gaps, three concrete fixes | CV file + pasted job description |
| Meetings | Transcript turned into summary, decisions, action items, open questions | Pasted transcript or text file |
| Private Notes | Notes encrypted at rest, opened with your password | Title, text, password |

## How it works

The app is FastAPI (`app/main.py`) serving a vanilla JavaScript
front end from `app/static/`. Storage is one SQLite file,
`privateai.db` by default, with five tables: `documents`, `chunks`,
`chats`, `messages`, and `notes` (`app/database.py`).

Documents and code go through the same pipeline (`app/rag.py`):

- Text is split into overlapping chunks: 800 characters with 100
  characters of overlap for documents, 1200 with 150 of overlap
  for code.
- Each chunk is embedded with Ollama (`nomic-embed-text` by
  default) and the vector is stored as JSON in SQLite.
- When you ask a question, the question is embedded the same way
  and the top 4 chunks by cosine similarity are retrieved.
- Those chunks go to the chat model (`llama3.1` by default) with a
  system prompt that says to answer only from the context and to
  cite every factual claim like `[1]` or `[2]`. The answer streams
  back, and a Sources list is appended at the end.

Code zips are unpacked in memory and only recognised source
extensions are kept (`.py`, `.js`, `.ts`, `.c`, `.cpp`, `.java`,
`.go`, `.rs`, and others listed in `rag.py`); files over 200,000
bytes are skipped. Each chunk is prefixed with its file path, so
answers can point at `app/main.py` instead of guessing.

Resume Coach (`app/routers/resume.py`) reads the CV the same way
documents are read, then sends the CV (first 12,000 characters)
and the job description (first 8,000 characters) to the chat model
with a prompt that asks for matches with evidence, gaps, and
exactly three one-sentence fixes, and says plainly if the CV is
weak for the job.

Meetings (`app/routers/meetings.py`) takes a pasted transcript or
an uploaded text file (first 15,000 characters) and asks the model
for exactly four sections: Summary, Decisions, Action items, Open
questions. There is no live audio transcription; it works from
text transcripts only.

Private Notes (`app/routers/notes.py`) encrypts each note with
Fernet. The key comes from your password through PBKDF2-HMAC-SHA256
with 600,000 iterations. The password itself is never stored: every
request that opens a note carries the password, the key is derived
in memory, and a wrong password fails decryption with a 401. Note
titles are stored in plain text so the list can be shown; only the
note body is encrypted.

Chat history is kept per mode: questions and answers are saved in
the `chats` and `messages` tables, so earlier conversations can be
reopened.

## API

| Method | Endpoint | What it does |
|---|---|---|
| POST | `/api/docs/upload` | Upload a PDF, TXT or Markdown file |
| GET | `/api/docs/documents` | List uploaded documents |
| DELETE | `/api/docs/documents/{id}` | Delete a document and its chunks |
| POST | `/api/docs/ask` | Stream a cited answer |
| GET | `/api/docs/chats` | List past chats |
| GET | `/api/docs/chats/{id}` | Read one chat's messages |
| POST | `/api/code/upload` | Upload a codebase zip |
| POST | `/api/code/ask` | Stream a code answer |
| POST | `/api/resume/analyze` | CV vs job description feedback |
| POST | `/api/meetings/summarize` | Transcript summary |
| POST | `/api/notes` | Save an encrypted note |
| GET | `/api/notes` | List note titles |
| POST | `/api/notes/{id}/open` | Decrypt one note |
| DELETE | `/api/notes/{id}` | Delete a note |
| GET | `/api/health` | Check the Ollama connection |

Uploading or asking without Ollama running returns HTTP 503 with a
message telling you to start Ollama and pull the model. Uploading
an unsupported file type returns HTTP 400. Asking with no documents
uploaded returns HTTP 400.

## Build and run

Requirements: Python 3.10 or newer, and Ollama running on the same
machine.

```bash
# 1. Install Ollama from https://ollama.com, then pull the models (one time)
ollama pull llama3.1
ollama pull nomic-embed-text

# 2. Install the app
pip install -r requirements.txt

# 3. Run it
uvicorn app.main:app --reload
```

Open http://127.0.0.1:8000 in your browser.

Pick different models with environment variables:

```bash
CHAT_MODEL=mistral EMBED_MODEL=nomic-embed-text uvicorn app.main:app
```

`OLLAMA_URL` (default `http://localhost:11434`) and
`PRIVATEAI_DB` (default `privateai.db`) can also be set the same
way. The app, Ollama, and both models were run on this Linux VM
on 11 Dec 2026 (see Screenshots above).

## Requirements

- Python 3.10 or newer
- Ollama running locally, with `llama3.1` and `nomic-embed-text`
  pulled (a few GB of downloads, one time)
- Dependencies in `requirements.txt`: FastAPI, Uvicorn,
  python-multipart, pypdf, httpx, cryptography

## Honest limitations

- You need Ollama and a few GB of model downloads; answers are
  slower than cloud AI on weak machines. On the small shared
  Linux VM used for this README the Ollama binary download is
  1.6 GB and the two models are 5.2 GB together; downloads ran
  at about 2.5 MB/s shared, so `llama3.1` alone took about 30
  minutes to pull, and the model holds about 5 GB of RAM while
  it runs. Give the machine room for the models.
- Phone layout (fixed 11 Dec 2026, PR #1): under 640px the sidebar stacks on top and the main panel takes the full width. The phone screenshot above still shows the old layout, taken before the fix.
- Answer quality depends on the models you pull.
- Scanned PDFs (images with no text layer) give no readable text;
  there is no OCR. Word and PowerPoint files are not supported.
- Meeting notes work from transcripts; there is no audio
  transcription.
- The notes salt is a fixed constant, not random per vault.
- This is a personal tool, not hardened for multi-user hosting:
  no login, no rate limiting, no authentication on any endpoint.

## Roadmap

- Scanned PDFs via OCR, Word and PowerPoint support
- One-click modes: summarise, explain simply, extract action items
- Click-to-source highlighting in the document
- Audio transcription for meetings
- Conversation memory across sessions

## License

MIT. Not affiliated with Ollama or Meta.
