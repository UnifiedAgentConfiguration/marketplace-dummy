## Playwright testing

- Work from the directory containing `playwright.config.*` and inspect `package.json` before running scripts.
- Run browser tests with `npx playwright test`; run a focused spec first with `npx playwright test <spec-path>` when practical.
- Run `npm run lint` if this project defines a lint script. Use the package manager indicated by the lockfile.
- When browser binaries are missing, install them with `npx playwright install` before retrying. Include the failing spec name and the Playwright trace or report location when a test fails.
