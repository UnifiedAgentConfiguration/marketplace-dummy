## React development

- Work from this app's directory and inspect `package.json` before running scripts. Use the package manager indicated by the lockfile.
- Run the configured linter with `npm run lint` when that script exists; use the equivalent package manager command for pnpm or Yarn.
- Run unit tests with `npm run test -- --run` when the test script uses Vitest. For Jest or another runner, use the test script and non-interactive flag documented by this app.
- Check the app's build with `npm run build` when changing components, routing, or build configuration. Report missing scripts instead of assuming they are available.
