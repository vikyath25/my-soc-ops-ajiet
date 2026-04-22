---
name: Soc Ops
description: "Social Bingo game for in-person mixers. FastAPI + Jinja2 + HTMX project with TDD agents and design-first workflows."
---

# Soc Ops Workspace Guide

**Soc Ops** is a social bingo game where players find people matching questions to mark bingo cards (5 in a row = win!). Built with FastAPI, Jinja2, and HTMX with comprehensive testing and a dedicated lab curriculum.

---

## 🏗️ Architecture

### Backend
- **Framework:** FastAPI (serving on `http://localhost:8000`)
- **Sessions:** Cookie-based with `SessionMiddleware`
- **Core Modules:**
  - `app.main` — Server entry point, routes
  - `app.game_logic` — Board generation, win detection, game mechanics
  - `app.game_service` — Game state management and session registry
  - `app.models` — Pydantic data models (GameState, BingoSquareData, etc.)
  - `app.data` — Questions and constants

### Frontend
- **Templating:** Jinja2 templates in `app/templates/` (base, home, components)
- **Interactivity:** HTMX for dynamic updates without full page reloads
- **Styling:** Custom CSS utilities in `app/static/css/app.css` (flexbox, grid, spacing, colors)
- **No external CSS framework** — Utilities are hand-crafted and composable

### Testing
- **Framework:** pytest (25 tests, all passing)
- **Coverage:** API endpoints (`test_api.py`) and game logic (`test_game_logic.py`)
- **Run:** `uv run pytest` or task `python: test`

---

## 🛠️ Development Setup

### Prerequisites
- **Python 3.13+** (required)
- **uv** (package manager; pre-installed)

### Quick Start
```bash
cd /workspaces/my-soc-ops-ajiet
uv sync              # Install dependencies
uv run pytest        # Run tests (25/25 passing)
uv run uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
# Or use VS Code task: "python: run"
```

### Available Commands
| Command | Task ID | Purpose |
|---------|---------|---------|
| `uv run uvicorn app.main:app --reload --host 0.0.0.0 --port 8000` | `python: run` | Start dev server with hot reload |
| `uv run pytest` | `python: test` | Run full test suite |
| `uv run ruff check .` | `python: lint` | Lint with Ruff (target: py313) |

### Dependencies
- **Runtime:** FastAPI, Uvicorn, Jinja2, itsdangerous
- **Dev:** pytest, httpx, ruff
- See `pyproject.toml` for pinned versions

---

## 📚 Project Structure

```
.github/
├── instructions/          # Reusable coding guidelines
│   ├── general.instructions.md (no Simple Browser)
│   ├── css-utilities.instructions.md
│   └── frontend-design.instructions.md
├── prompts/               # Single-task workflows
│   ├── setup.prompt.md (dev environment setup)
│   └── cloud-explore.prompt.md
├── agents/                # Multi-step orchestrators
│   ├── tdd.agent.md (orchestrator: red → green → refactor)
│   ├── tdd-red.agent.md, tdd-green.agent.md, tdd-refactor.agent.md
│   ├── pixel-jam.agent.md (iterative UI design)
│   ├── quiz-master.agent.md (question curation)
│   ├── ui-review.agent.md
│   └── cloud-explore.agent.md

app/
├── main.py               # FastAPI entry point
├── game_logic.py         # Board generation, win detection
├── game_service.py       # Session management
├── models.py             # Pydantic schemas
├── data.py               # Questions (24 per game)
├── static/
│   ├── css/app.css       # Custom utility classes
│   └── js/htmx.min.js    # HTMX library
└── templates/
    ├── base.html         # Layout wrapper
    ├── home.html         # Entry point
    └── components/       # Reusable components
        ├── bingo_board.html
        ├── game_screen.html
        └── ...

tests/
├── test_api.py           # Endpoint tests
└── test_game_logic.py    # Game mechanics tests

workshop/                 # Lab curriculum (EN, ES, PT-BR)
├── 00-overview.md
├── 01-setup.md
├── 02-design.md
├── 03-quiz-master.md
├── 04-multi-agent.md
└── 05-complete.md

docs/                     # Public documentation
├── index.html
├── step.html
└── styles.css (light theme)
```

---

## 🧪 Testing & Code Quality

### Test Strategy
1. **Unit Tests:** Isolated logic testing (board generation, win detection)
2. **Integration Tests:** API endpoint flows and session handling
3. **Run Often:** Use `python: test` task before committing

### Code Style
- **Linter:** Ruff (configured for Python 3.13)
- **Rules:** E (errors), F (pyflakes), I (imports), N (naming), W (warnings)
- **Line Length:** 88 characters
- **Run:** `uv run ruff check .` (or `python: lint` task)

---

## 🎨 Frontend & Styling

### CSS Utilities
Custom utility classes (no Tailwind). See [css-utilities.instructions.md](.github/instructions/css-utilities.instructions.md) for full reference.

**Common patterns:**
```html
<div class="flex flex-col items-center gap-1 p-4">
  <button class="px-4 py-2 bg-blue-600 text-white rounded">Click me</button>
</div>
```

### HTMX Integration
- **Entry Point:** `app/templates/home.html`
- **Dynamic Routes:** `/start` (POST), `/toggle/{square_id}` (POST), `/check-win` (POST)
- **Responses:** Partial HTML for efficient updates
- **⚠️ Important:** Full browser required (not Simple Browser); HTMX needs real browser session

---

## 🤖 AI Agents & Workflows

### Core Agents

#### **TDD Supervisor** (`tdd.agent.md`)
Orchestrate full TDD cycle: red → green → refactor
```
User request → TDD Red (write tests) → TDD Green (minimal impl) → Tests pass? → TDD Refactor → Summary
```
Use when implementing features with test-first discipline.

#### **Pixel Jam** (`pixel-jam.agent.md`)
Design-first UI iteration with live feedback loop
- Break design into atomic changes
- Visually review each iteration with Playwright
- Document decisions in design spec
Use when iterating on UI/UX.

#### **Quiz Master** (`quiz-master.agent.md`)
Curate engaging icebreaker bingo questions
- Balance difficulty (easy, medium, bold)
- Mix categories (personal, work, fun/random)
- Inclusive, low-stakes, conversation-starters
Use when refreshing game questions or creating themed question sets.

#### **UI Review** (`ui-review.agent.md`)
Evaluate interface polish, accessibility, responsiveness
Use for design feedback before committing UI changes.

### Available Instructions
- **General** — No Simple Browser; full browser required
- **CSS Utilities** — Styling patterns and utility classes (no Tailwind)
- **Frontend Design** — Principles for creative, polished UI (avoids generic AI aesthetics)

---

## 📖 Lab Curriculum

The `workshop/` folder contains a 5-part structured lab guide (English, Spanish, Portuguese):

| Part | Topic | File |
|------|-------|------|
| **00** | Overview & Checklist | `00-overview.md` |
| **01** | Setup & Context Engineering | `01-setup.md` |
| **02** | Design-First Frontend | `02-design.md` |
| **03** | Custom Quiz Master Agent | `03-quiz-master.md` |
| **04** | Multi-Agent Development | `04-multi-agent.md` |
| **05** | Complete Solution | `05-complete.md` |

👉 **Start here:** `workshop/GUIDE.md` for orientation or jump to any part.

---

## 🎮 Game Mechanics

### Board Generation
- 5×5 grid (25 squares)
- Center square = FREE SPACE (auto-marked)
- 24 random questions (from `app/data.QUESTIONS`)
- New board per session

### Win Condition
- Mark 5 in a row (horizontal, vertical, or diagonal)
- Detects using `game_logic.check_win_condition(board)`

### Session Flow
1. Player lands on `/` → home screen
2. Click "Start Game" (POST `/start`)
3. Board appears, click to mark squares (POST `/toggle/{id}`)
4. Auto-check for win (POST `/check-win`)
5. Win modal displays → option to play again

---

## 🚀 Deployment & Browser

### Running Locally
```bash
uv run uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```
- Accessible at `http://localhost:8000`
- Auto-reloads on file changes
- Use the `python: run` task in VS Code

### Browser Requirement
⚠️ **Full browser only.** HTMX requires:
- Real session cookies
- Full HTTP semantics
- Complete DOM manipulation

**Do NOT use:** VS Code Simple Browser or `open_simple_browser`  
**Do use:** `"$BROWSER" http://localhost:8000` or manual navigation

---

## 📝 Conventions

### Naming
- **Modules:** snake_case (`game_logic.py`)
- **Classes:** PascalCase (`BingoSquareData`)
- **Functions:** snake_case (`check_win_condition`)
- **Templates:** kebab-case (`bingo-board.html`)

### Code Organization
- **Models:** `app/models.py` — all Pydantic schemas
- **Logic:** `app/game_logic.py` — pure game functions (no state)
- **State:** `app/game_service.py` — session registry and GameSession
- **Routes:** `app/main.py` — FastAPI endpoints
- **Data:** `app/data.py` — constants and static data

### Commits & PRs
- Link to workshop part if implementing a feature
- Include test coverage in PRs
- Reference any design decisions in commit message
- Example: `feat: add new question set for "Travel" theme (Quiz Master agent, Part 03)`

---

## 🔗 Quick Links

- **README:** [README.md](../../README.md)
- **Contributing:** [CONTRIBUTING.md](../../CONTRIBUTING.md)
- **Code of Conduct:** [CODE_OF_CONDUCT.md](../../CODE_OF_CONDUCT.md)
- **License:** [LICENSE](../../LICENSE) (MIT)
- **Workshop:** [workshop/GUIDE.md](../../workshop/GUIDE.md)

---

## 💡 Pro Tips

1. **Hot Reload:** Save a file → uvicorn auto-restarts → refresh browser (no restart needed)
2. **Test-Driven:** Use `tdd.agent.md` to enforce red-green-refactor cycle
3. **Design Iteration:** Use `pixel-jam.agent.md` with Playwright for visual feedback
4. **AI-Powered Questions:** Use `quiz-master.agent.md` to generate themed questions
5. **Linting:** Run `ruff check .` before committing
6. **Lab Curriculum:** Work through workshop parts for structured learning

---

## ❓ Troubleshooting

| Issue | Solution |
|-------|----------|
| Tests fail after changes | Run `uv run pytest` to confirm. If failing, use `tdd-red.agent.md` to write tests first. |
| Styling looks off | Check `app/static/css/app.css` — CSS utilities might need extension. See `css-utilities.instructions.md`. |
| HTMX not updating | Ensure full browser (not Simple Browser). Check console for errors. Verify route returns partial HTML. |
| Server won't start | Check port 8000 is free: `lsof -i :8000`. Kill process if needed: `pkill -f uvicorn`. |
| Lint errors | Run `uv run ruff check . --fix` to auto-fix (if possible). See `pyproject.toml` for rules. |

---

**Happy building! 🎉** Start with the workshop, use agents for structured workflows, and refer back to this guide as needed.
