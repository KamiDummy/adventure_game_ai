# AI Adventure Game

A full-stack web app that turns any theme into a playable choose-your-own-adventure story. Enter a theme, and an LLM writes a complete branching story with multiple endings for you to explore.

![A generated story with three choices](docs/story.png)

## Features

- **Generated from any theme:** each request asks the model for a title, branching scenes, and both winning and losing endings.
- **Background generation:** the API returns a job ID immediately, and the UI polls it while the story is written.
- **Structured output:** responses are parsed and validated with Pydantic before a story is saved.
- **Saved stories:** every story has its own URL (`/story/:id`) and can be replayed without another LLM call.

## Tech stack

| Layer | Technologies |
|---|---|
| Frontend | React 19, React Router, Axios, Vite |
| Backend | Python 3.14, FastAPI, Pydantic, SQLAlchemy |
| AI | OpenAI (`gpt-5-mini`) through LangChain |
| Database | SQLite |
| Tooling | uv, npm, ESLint |

## How it works

```mermaid
sequenceDiagram
    actor Player
    participant UI as React app
    participant API as FastAPI
    participant DB as Database
    participant LLM as OpenAI

    Player->>UI: Enter a theme
    UI->>API: POST /api/stories/create
    API->>DB: Save pending job
    API-->>UI: Job ID
    API->>LLM: Request story (background task)
    loop Until the job finishes
        UI->>API: GET /api/jobs/{job_id}
        API-->>UI: Job status
    end
    LLM-->>API: Story as JSON
    API->>DB: Validate, then save story and nodes
    UI->>API: GET /api/stories/{story_id}/complete
    API-->>UI: Full story tree
    UI-->>Player: Play the story
```

The model returns the story as a nested tree. The backend walks it recursively and stores each scene as a row, with choices pointing to the next scene by ID. The frontend loads the whole story once, so making a choice needs no further requests.

## Getting started

### Prerequisites

- [uv](https://docs.astral.sh/uv/), which can install Python 3.14 for you
- [Node.js](https://nodejs.org/) 22.22+ or 24+
- An [OpenAI API key](https://platform.openai.com/api-keys) with available credits

### 1. Clone the repository

```bash
git clone https://github.com/KamiDummy/adventure_game_ai.git
cd adventure_game_ai
```

### 2. Start the backend

Create `backend/.env`:

```env
DATABASE_URL=sqlite:///./database.db
OPENAI_API_KEY=your-api-key
ALLOWED_ORIGINS=http://localhost:5173
```

Then install the dependencies and run the server:

```bash
cd backend
uv sync
uv run main.py
```

The API runs at `http://localhost:8000`. Database tables are created on startup.

### 3. Start the frontend

In a second terminal, from the repository root:

```bash
cd frontend
npm install
npm run dev
```

Open `http://localhost:5173`. Vite proxies `/api` requests to the backend.

## API

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/stories/create` | Start generating a story from `{ "theme": "pirates" }` |
| `GET` | `/api/jobs/{job_id}` | Get the status of a generation job |
| `GET` | `/api/stories/{story_id}/complete` | Get a story with all its scenes and choices |

Interactive documentation is available at `http://localhost:8000/docs` while the backend is running.

## Project structure

```text
adventure_game_ai/
├── backend/
│   ├── core/        # Settings, prompts, and story generation
│   ├── db/          # Database connection and sessions
│   ├── models/      # SQLAlchemy models
│   ├── routers/     # API endpoints
│   ├── schemas/     # Request and response schemas
│   └── main.py      # Application entry point
├── docs/            # README images
└── frontend/
    └── src/
        ├── components/  # Input, loading, and gameplay UI
        └── App.jsx      # Routes
```
