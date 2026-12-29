# Contributing to Codebase Atlas

Thanks for your interest in contributing to Codebase Atlas! This guide covers the
local setup and the checks to run before opening a pull request.

## Prerequisites

- [Node.js](https://nodejs.org/) and npm
- [Visual Studio Code](https://code.visualstudio.com/)
- Git

Check the Node.js version requirement in `package.json` and the VS Code engine
requirement before starting.

## Set up the project

1. Fork the repository on GitHub and clone your fork.
2. Open a terminal in the project directory.
3. Install dependencies:

   ```bash
   npm install
   ```

4. Open the project folder in VS Code.

## Build and validate your changes

Run these commands from the repository root:

```bash
npm run compile
npm run lint
npm test
```

- `npm run compile` runs the TypeScript compiler.
- `npm run lint` checks the source under `src` with ESLint.
- `npm test` runs the VS Code extension tests. The test command uses a VS Code
  test host, so make sure the environment can launch it.

You can also press **F5** in VS Code to launch an Extension Development Host and
try the extension manually.

Please include the checks you ran in your pull-request description. If a check
cannot run in your environment, mention that rather than implying it passed.

## Make a focused change

- Create a descriptive branch for your work (for example,
  `docs/clarify-setup` or `fix/dependency-scan`).
- Keep pull requests focused on one change where practical.
- Update relevant documentation when behavior or supported capabilities change.
- Avoid claiming support for a language, framework, or feature unless it is
  implemented and verified.
- Do not include real credentials, tokens, or private project data in commits.

## Open a pull request

1. Push your branch to your fork.
2. Open a pull request from your branch into the upstream repository's
   `main` branch.
3. Explain the problem or motivation and summarize the change.
4. List the validation commands you ran and their results.
5. Link any related issue or discussion, if applicable.

A maintainer may ask for changes or clarification during review. Thank you for
helping improve Codebase Atlas!
