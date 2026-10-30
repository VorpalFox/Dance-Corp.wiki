# Development

## Requirements

- [Node.js](https://nodejs.org/) 24 and npm
- The [Ionic CLI](https://ionicframework.com/docs/cli): `npm install -g @ionic/cli`
- For the desktop app: [Rust](https://www.rust-lang.org/tools/install) and the [Tauri prerequisites](https://tauri.app/start/prerequisites/)
- For the Firestore rules tests: Java 21 or later (a JRE is enough), used by the Firestore emulator

## Running the app

```bash
npm install
ionic serve          # web app on http://localhost:8100
npx tauri dev        # desktop app
npx tauri build      # desktop installers
```

| Command | Description |
|---|---|
| `npm run lint` | Run ESLint on the project |
| `npm run build` | Build the web app |
| `npm run reinstall` | Delete `node_modules` and the lock file, then reinstall |

## Tests

Tests live in the [tests](https://github.com/Fx73/Dance-Corp/tree/master/tests) folder, apart from the code, and run with [Vitest](https://vitest.dev/):

| Folder | What it tests | Command |
|---|---|---|
| `tests/unit/` | Unit tests, mirroring `src/app/` (chart parsing, DTOs, beat timeline, difficulty evaluation…) | `npm test` |
| `tests/simulation/` | Whole games played by the real `GameManager` on a fake clock: timing windows, score, holds, mines, fail | `npm test` |
| `tests/firestore/` | Firestore rules, against a local emulator: the real databases are never touched | `npm run test:rules` |

`npm run test:coverage` adds a coverage report in `coverage/`.

A bug found by a test and not fixed yet is listed in [KNOWN_ISSUES.md](https://github.com/Fx73/Dance-Corp/blob/master/Documentation/KNOWN_ISSUES.md) and tested with `it.fails`: the test turns red once the bug is fixed, and is then switched to `it`.

## Environments

Two Firebase projects keep production apart from development:

| | Development | Production |
|---|---|---|
| **Firebase project** | `dance-corp-dev` | `dance-corp` |
| **Used by** | `ionic serve`, `tauri dev`, the `dev` branch, PR previews | the `master` branch |

[tools/copy-prod-to-dev.mjs](https://github.com/Fx73/Dance-Corp/blob/master/tools/copy-prod-to-dev.mjs) refreshes the dev catalog from production. User data is never copied.

## CI/CD

GitHub Actions handle the whole pipeline:

- **Pull requests**: lint, unit and simulation tests, Firestore rules tests, web build, desktop build, and a Firebase preview channel for 7 days.
- **Push on `dev`**: patch version bump, then deployment to the dev project.
- **Pull request `dev` → `master`**: minor version bump.
- **Push on `master`**: deployment to production and a `vX.Y.Z` release tag.

The version is never changed by hand, except for a new major.

## Contributing

- `master` only holds released versions and is updated through pull requests from `dev`.
- Features start from `dev` on their own branch, and come back to `dev` through a pull request.
- Lint, build and tests must pass before any commit. Gameplay changes come with a simulation test, and Firestore rules changes with their rules tests.
- Code style, naming and layering rules are described in [CLAUDE.md](https://github.com/Fx73/Dance-Corp/blob/master/CLAUDE.md).

The [Documentation](https://github.com/Fx73/Dance-Corp/tree/master/Documentation) folder tracks the state of the project:

- [KNOWN_ISSUES.md](https://github.com/Fx73/Dance-Corp/blob/master/Documentation/KNOWN_ISSUES.md): bugs found and not fixed yet
- [MISSING_FEATURES.md](https://github.com/Fx73/Dance-Corp/blob/master/Documentation/MISSING_FEATURES.md): what the engine does not support yet
- [TO_VERIFY.md](https://github.com/Fx73/Dance-Corp/blob/master/Documentation/TO_VERIFY.md): changes waiting for a manual check
