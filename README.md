[![Playwright Tests in Docker](https://github.com/mariuspop2306/playwright-mariuspop-framework/actions/workflows/playwright.yml/badge.svg)](https://github.com/mariuspop2306/playwright-mariuspop-framework/actions/workflows/playwright.yml)

# Playwright Test Automation Framework

UI and API test automation framework for [saucedemo.com](https://www.saucedemo.com), built with:

- Playwright
- TypeScript
- Page Object Model
- Custom Fixtures
- GitHub Actions
- Docker
 
## Features

- ✅ UI Tests
- ✅ API Tests
- ✅ Worker Fixtures
- ✅ Parallel Execution
- ✅ Trace Viewer
- ✅ HTML Reports

## Setup

Copy `.env.example` to `.env` and fill in the values.

## Run locally

```bash
npm install
npx playwright install
npm test
```

## Run in Docker

```bash
docker compose up --build
```