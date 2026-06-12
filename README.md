# Test Automation Boilerplate

A collection of ready-to-use, framework-agnostic starter projects for UI and end-to-end test automation. Each folder is a self-contained boilerplate you can copy out and point at your own application — no company- or project-specific configuration baked in.

The example tests target public demo sites (e.g. `the-internet.herokuapp.com`, `example.cypress.io`) so every project runs out of the box. Swap the base URL for your own app to get started.

## What's included

| Stack | Variant | Language | Folder |
|-------|---------|----------|--------|
| **Cypress** | Cucumber (BDD) | TypeScript | [`Cypress/Cypress-cucumber`](Cypress/Cypress-cucumber) |
| **Cypress** | Mocha | TypeScript | [`Cypress/Cypress-mocha`](Cypress/Cypress-mocha) |
| **Playwright** | Cucumber (BDD) | TypeScript | [`Playwright/playwright-cucumber`](Playwright/playwright-cucumber) |
| **Playwright** | Mocha + Allure | TypeScript | [`Playwright/playwright-mocha`](Playwright/playwright-mocha) |
| **Playwright** | Native runner + Allure | TypeScript | [`Playwright/playwright-native`](Playwright/playwright-native) |
| **WebdriverIO** | Cucumber (BDD) | TypeScript | [`WebdriverIO/WDIO-cucumber`](WebdriverIO/WDIO-cucumber) |
| **WebdriverIO** | Mocha | TypeScript | [`WebdriverIO/WDIO-mocha`](WebdriverIO/WDIO-mocha) |
| **Selenium** | pytest | Python | [`pytest-selenium`](pytest-selenium) |
| **Selenium** | WebDriver | Python | [`selenium-webdriver`](selenium-webdriver) |
| **Behave** | Cucumber (BDD) | Python | [`Behave`](Behave) |

## Repository layout

```
.
├── Cypress/            # Cypress projects (cucumber, mocha)
├── Playwright/         # Playwright projects (cucumber, mocha, native)
├── WebdriverIO/        # WebdriverIO projects (cucumber, mocha)
├── Behave/             # Python Behave (BDD) + Selenium
├── pytest-selenium/    # Python pytest + Selenium
├── selenium-webdriver/ # Python Selenium WebDriver
└── .github/workflows/  # CI pipelines for each stack (with Allure reporting)
```

## Getting started

Each project has its own `README.md` with exact setup and run commands. The general flow:

### JavaScript / TypeScript projects (Cypress, Playwright, WebdriverIO)

```bash
cd <project-folder>      # e.g. Playwright/playwright-native
npm install
# Playwright only — install browser binaries once:
npx playwright install
npm run run              # see each project's README for all scripts
```

### Python projects (Behave, pytest-selenium, selenium-webdriver)

```bash
cd <project-folder>      # e.g. pytest-selenium
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
pytest                   # or: behave (for the Behave project)
```

## Features

- **Multiple runners and styles** — pick BDD (Cucumber/Behave) or spec-style (Mocha/pytest).
- **Cross-browser ready** — Chromium/Chrome, Edge, Firefox, and WebKit where the runner supports it.
- **Page Object friendly** — folder structure separates pages, steps, features, and utilities.
- **Allure reporting** — wired up for the Playwright and Cypress projects.
- **CI out of the box** — GitHub Actions workflows under [`.github/workflows`](.github/workflows), one per stack.

## How to use as a boilerplate

1. Copy the folder for the stack you want into your own repository.
2. Update the base URL / app entry point in the project's config (`playwright.config.ts`, `cypress.config.ts`, `wdio.conf.ts`, `conftest.py`, or `environment.py`).
3. Replace the example feature/spec with your first real test.
4. Keep or remove the matching workflow in `.github/workflows`.

## Contributing

Issues and pull requests are welcome — new framework variants, dependency bumps, and documentation improvements all help keep these starters current.
