## 📁 Project Directory Structure

> Keep everything modular, scalable, and easy to navigate.

```
roomease-monorepo/
├── apps/
│   ├── backend/
│   │   └── app/
│   │       ├── core/            # Config, settings
│   │       ├── crud/            # Business logic per feature
│   │       ├── db/              # Database session, engine
│   │       ├── models/          # SQLAlchemy models (this folder contains subfolders for each model domain, e.g., Users/users.py)
│   │       ├── routes/          # FastAPI routers with model name as prefix (e.g., users.py, booking.py)
│   │       ├── schemas/         # Pydantic schemas, grouped by model name
│   │       └── main.py          # FastAPI entrypoint
│   └── frontend/                # Flutter frontend project
│       └── lib/
│           ├── core/            # Network config, global constants
│           ├── features/        # Feature-based folders (auth, owner, tenant)
│           └── shared/          # Shared widgets, constants, helpers
├── shared/                      # Cross-platform models or constants
├── scripts/                     # Seeders, DB init, migration helpers
├── docs/                        # Documentation, plans, diagrams
├── .env                         # Environment variables
├── .gitignore                   # Git ignore rules
└── README.md                    # Project overview
```

---

## 🧱 Naming Rules

- **Python files/folders**: `snake_case`
- **Dart files**: `snake_case`
- **Dart classes**: `PascalCase`
- **Import order**: standard library → third-party → local imports

## 🔄 Git Commit Guidelines

```bash
# Examples:
git commit -m "feat(auth): implement JWT login"
git commit -m "fix(booking): fix date overlap bug"
git commit -m "docs: add project directory rules"
```

**Commit Prefixes**:
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Markdown or code comments
- `refactor`: Code cleanup or restructure
- `test`: Add or update tests
- `chore`: Devops, configs, minor fixes

---

## 🚀 Trae AI IDE Tips

- 🪟 Use split view: backend (FastAPI) on one side, frontend (Flutter) on the other
- 📌 Pin your high-usage files: `main.py`, `main.dart`, `config.dart`, `routes/init.py`
- 📂 Use terminal inside Trae AI for:
  - Running `alembic`, `flutter run`, or `uvicorn`
  - Linting with `black` or `ruff`
  - Git workflow

---

## 🧪 Debugging & Testing Practices

- 🧪 Test API endpoints using Postman or Thunder Client
- 🔁 Use Flutter hot reload often to iterate faster
- 🧾 Print/log before debugging complex issues:
  - Python: `print("user_id:", user.id)`
  - Dart: `debugPrint("Booking ID: $bookingId");`

---

## 📘 Documentation Habits

- ✅ Maintain `README.md` for your monorepo root
- 📁 Write markdown docs for business rules, API contracts, and planning in `/docs/`
- 🧠 Use `project-plan.md` to track your progress phase by phase

---

## 🧠 Personal Development Rules

- 🔍 Every unknown concept → Google it, Ask ChatGPT, or Note it down
- 🧱 Treat every build like a production build (modular, readable, secure)
- 📅 Push code regularly, commit frequently, test your logic in small chunks

---

Stay disciplined, stay modular, and grow every sprint 💪

## Project Management
- Strictly follow the phase-by-phase approach outlined in `project-plan.md`
- Implement features according to the current project phase

## Environment Setup

### Python Virtual Environment

All backend development must be performed inside the designated Python virtual environment to ensure dependency isolation.

- **Path**: `apps/backend/app/venv`
- **Activation**: To activate the virtual environment, run the following command from the project root:
  ```bash
  source apps/backend/app/venv/bin/activate
  ```
- **Note**: Ensure all Python packages are installed and managed within this environment.
