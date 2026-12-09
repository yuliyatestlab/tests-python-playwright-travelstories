# TravelStories - UI & API Test Automation

[![Run Tests](https://github.com/yuliyatestlab/tests-python-playwright-travelstories/actions/workflows/tests.yml/badge.svg?branch=main)](https://github.com/yuliyatestlab/tests-python-playwright-travelstories/actions/workflows/tests.yml)
![Python 3.12](https://img.shields.io/badge/python-3.12-blue)
![Playwright](https://img.shields.io/badge/playwright-python-green)

End-to-end test automation for [TravelStories](https://yuliyatestlab.pythonanywhere.com), a travel blog platform where users share travel stories. Built with Flask, Supabase, and Bootstrap. The suite covers UI flows and API endpoints, with a smoke subset that runs on every pull request.

Live Allure report: https://yuliyatestlab.github.io/tests-python-playwright-travelstories/

## What's covered

- UI: registration/login, creating and editing a story, viewing a story page, search
- API: stories endpoints: status codes, response structure, negative cases

## Project structure

```
.
├── .github/workflows/   # CI pipeline
├── api/                 # API client used by API tests
├── pages/               # Page Objects (e.g. StoryPage)
├── tests/
│   ├── api/             # API tests
│   └── ui/
│       └── smoke/       # smoke subset, runs on every PR
├── conftest.py          # fixtures and automatic markers
├── pytest.ini           # pytest config
└── requirements.txt
```

## Setup

Requires Python 3.12.

```bash
git clone https://github.com/yuliyatestlab/tests-python-playwright-travelstories.git
cd tests-python-playwright-travelstories
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
playwright install
```

## Configuration

The application URL is set with `base_url` in `pytest.ini`.

Tests that log in read credentials from environment variables. Use an account that already exists in the app (register one on the site first):

| Variable | Description |
|---|---|
| `TEST_EMAIL` | Test account email |
| `TEST_PASSWORD` | Test account password |

```bash
# Mac/Linux
export TEST_EMAIL=your-email
export TEST_PASSWORD=your-password

# Windows (PowerShell)
$env:TEST_EMAIL="your-email"
$env:TEST_PASSWORD="your-password"
```

In CI these are stored as GitHub repository secrets.

## Running tests

```bash
pytest                  # all tests
pytest tests/api        # API tests only
pytest tests/ui         # UI tests only
pytest -m smoke         # smoke tests only
```

## Allure report

Install the [Allure CLI](https://allurereport.org/docs/install/), then run:

```bash
pytest --alluredir=allure-results
allure serve allure-results
```

The latest report from nightly and manual CI runs is published here: [Live Allure report](https://yuliyatestlab.github.io/tests-python-playwright-travelstories/)

## CI strategy

| Trigger | What runs |
|---|---|
| Pull request / push to `main` | Smoke tests |
| Nightly (06:00 UTC) | Full suite |
| Manual run | Smoke or full suite (your choice) |

Failed runs upload Playwright traces as artifacts.

## Design decisions

- **Page Object Model:** UI logic lives in `pages/`, so tests read as user flows and selectors change in one place.
- **Automatic markers:** `conftest.py` tags tests as `ui`, `api` or `smoke` by folder, so no test needs manual tagging.
- **Migrated from Selenium to Playwright** for built-in auto-waiting and tracing.

## Technologies used

- Python
- pytest
- Playwright
- requests
- Allure
- GitHub Actions

## License

This project is licensed under the MIT License.