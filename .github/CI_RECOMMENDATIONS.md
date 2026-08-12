# CI Recommendations

Findings & recommended changes:

- Ensure workflows run on ubuntu-latest to match Linux optional native deps. Example job matrix:

  runs-on: ubuntu-latest

- Run the same verification steps that pass locally:
  - npm ci
  - npx tsc --noEmit
  - npm run lint
  - npm test
  - npm run build

- Cache node modules for speed, but ensure optional native packages are still resolvable on the runner.

- Add a matrix including node 22 (22.x) and optionally node 24 if you intend to support it.

- If the lockfile was generated on macOS, consider rebuilding the lockfile on Linux in a test job to ensure Linux native optionals are present.

