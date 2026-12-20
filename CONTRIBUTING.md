# Contributing

Thanks for helping improve the Nigerian CGPA API. This is a small single-file Express app, so the workflow is short.

## Getting set up

1. Fork the repo and clone your fork.
2. Install dependencies: `npm install`
3. Start the dev server with auto-reload: `npm run dev` (or `npm start` without reload).
4. The API runs on `http://localhost:3000` unless you set `PORT`.

## Making a change

1. Create a branch from `main`: `git checkout -b fix/short-description`
2. Make your change in `server.js`. Keep the existing style: CommonJS `require`, two-space indent, double quotes.
3. If you change grading data (`SCORE_BANDS`, `DEGREE_CLASSES`, `GRADE_POINTS`) or a response shape, update `README.md` and the HTML docs page served at `/` in the same pull request.
4. Check the file parses: `node --check server.js`
5. There are no automated tests yet, so test by hand with `curl` against every endpoint you touched. The examples in the README are a good checklist; include the commands you ran in your PR description.

## Commit messages

Use short, imperative messages with a type prefix, for example:

- `fix: reject decimal scores between grade bands`
- `feat: add E grade option`
- `docs: correct transcript example`

## Pull requests

- One logical change per PR.
- Fill in the pull request template.
- Link the issue it closes, if any.

## Reporting bugs and requesting features

Use the issue templates under **Issues → New issue**. For bugs, include the exact request (method, path and body) and the response you got.

## Good first issues

See the **Known Limitations** section of the README; each item there is a ready-made task.
