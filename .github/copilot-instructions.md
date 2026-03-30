# Soc Ops — Workspace Instructions

## ✅ Development Checklist

Before committing:
- [ ] `uv run ruff check .` — no lint violations
- [ ] `uv run pytest` — all tests pass
- [ ] Code has type hints (parameters & returns)

## Overview

**Soc Ops** is a Social Bingo game for in-person mixers (Python, FastAPI, Jinja2, HTMX).

**Python**: 3.13+, snake_case, type hints · **Linting**: ruff (E, F, I, N, W; line-length: 88)

## Architecture

```
app/
├── main.py              # FastAPI + HTMX endpoints
├── models.py            # Pydantic models
├── game_logic.py        # Board generation, bingo detection
├── game_service.py      # GameSession (state via signed cookies)
├── data.py              # Question bank
├── templates/           # Jinja2 HTML + components
└── static/css/app.css   # Utility classes (flex, grid, spacing)
tests/
├── test_api.py          # API tests
└── test_game_logic.py   # Game logic tests
```

**State**: `GameSession` persists via signed cookies; HTMX does partial updates.

## Commands

```bash
uv run uvicorn app.main:app --reload --port 8000  # Dev server
uv run pytest                                       # Tests
uv run ruff check .                                 # Lint
uv run ruff format .                               # Format
```

## Key Conventions

**CSS**: Custom utilities in `app.css` (no framework) — `.p-4`, `.flex`, `.bg-accent`  
**HTMX**: State updates via endpoints; **use `"$BROWSER" http://localhost:8000`** (no Simple Browser)  
**Testing**: pytest with Arrange-Act-Assert; all flows covered (25 tests)  
**Session**: Game state in cookies — never bypass `GameSession`

## AI Gotchas

1. No Simple Browser — use full browser for HTMX
2. All functions must have type hints (Pydantic validation)
3. Bingo detection checks rows, columns, diagonals, corners
4. Run tests after every change

## Docs

[workshop/GUIDE.md](workshop/GUIDE.md) · [README.md](README.md) · [CONTRIBUTING.md](CONTRIBUTING.md)
