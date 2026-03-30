# Soc Ops — Workspace Instructions

**Soc Ops** is a Social Bingo game for in-person mixers built with Python, FastAPI, Jinja2, and HTMX.

## Code Style

- **Python**: snake_case functions/variables, type hints on all parameters and returns
- **Target**: Python 3.13+
- **Linting**: `uv run ruff check .` (E, F, I, N, W rules; line-length: 88)
- **Templates**: Jinja2 with HTML5; custom CSS utility classes
- **Imports**: Organized with ruff (stdlib, third-party, local)

Code follows Microsoft Open Source practices — see [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).

## Architecture

```
app/
├── main.py              # FastAPI routes + HTMX endpoints
├── models.py            # Pydantic models (GameState, BingoSquare)
├── game_logic.py        # Board generation, bingo detection, validation
├── game_service.py      # GameSession class (state management via signed cookies)
├── data.py              # Question bank + bingo card definitions
├── templates/           # Jinja2 HTML
│   ├── base.html        # Layout + macros
│   ├── home.html        # Entry point
│   └── components/      # Modular: bingo_board, bingo_modal, game_screen, start_screen
└── static/css/app.css   # Custom utility classes (flex, grid, spacing, colors)

tests/
├── test_api.py          # API endpoints (TestClient + httpx assertions)
└── test_game_logic.py   # Game logic unit tests (board, validation, detection)
```

**State Management**: `GameSession` manages game state server-side; state persisted via signed cookies (itsdangerous). HTMX handles partial page updates.

## Build & Test

```bash
# Development
uv run uvicorn app.main:app --reload --host 0.0.0.0 --port 8000

# Testing
uv run pytest              # Full test suite (25 tests)
uv run pytest -v          # Verbose output

# Linting
uv run ruff check .       # Check for violations
uv run ruff format .      # Auto-format code

# Production  
uv build                  # Build wheel
```

## Key Conventions

### Testing
- **Framework**: pytest (see `tests/test_*.py`)
- **Coverage**: Game logic (unit tests), API endpoints (integration tests)
- **Pattern**: Arrange-Act-Assert; use fixtures for session setup
- **CI**: Tests must pass before merging

### CSS & Styling
- Custom utility classes in `app/static/css/app.css` — **no external CSS framework**
- Pattern: `.p-4` (padding), `.mb-2` (margin-bottom), `.flex` (flexbox), `.grid` (grid)
- Color scheme: `.bg-accent`, `.bg-marked`, `.text-gray-700`
- Examples: [app/templates/base.html](app/templates/base.html), [app/static/css/app.css](app/static/css/app.css)
- See [.github/instructions/css-utilities.instructions.md](.github/instructions/css-utilities.instructions.md) for utility classes

### HTMX & Frontend
- HTMX handles interactivity without page reloads (see `hx-` attributes in templates)
- **Do NOT use VS Code Simple Browser** — HTMX requires a full browser; use `"$BROWSER" http://localhost:8000`
- State updates via HTMX endpoints in `app/main.py`
- See [.github/instructions/frontend-design.instructions.md](.github/instructions/frontend-design.instructions.md) for design patterns

## AI Agent Gotchas

1. **No Simple Browser**: Always start the dev server and confirm it's running; never try to preview with VS Code's Simple Browser
2. **Session Cookies**: Game state uses signed cookies — never bypass `GameSession` for state mutations
3. **Bingo Detection**: Logic in `game_logic.py` checks rows, columns, diagonals, AND corners; test thoroughly
4. **Type Hints Required**: Pydantic models enforce validation; all function signatures must be annotated
5. **Test-First**: Run `uv run pytest` after every change; the test suite is comprehensive (25 tests covering all flows)

## Documentation

- **Lab Guide**: [workshop/GUIDE.md](workshop/GUIDE.md) + [online docs](https://copilot-dev-days.github.io/agent-lab-python/) (setup, design, agents)
- **Project README**: [README.md](README.md)
- **Contributing**: [CONTRIBUTING.md](CONTRIBUTING.md)
