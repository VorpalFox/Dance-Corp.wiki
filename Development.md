# Development

## Requirements

- [Node.js](https://nodejs.org/) 24 and npm
- The [Ionic CLI](https://ionicframework.com/docs/cli): `npm install -g @ionic/cli`
- For the desktop app: [Rust](https://www.rust-lang.org/tools/install) and the [Tauri prerequisites](https://tauri.app/start/prerequisites/)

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

## Environments

Two Firebase projects keep production apart from development:

| | Development | Production |
|---|---|---|
| **Firebase project** | `dance-corp-dev` | `dance-corp` |
| **Used by** | `ionic serve`, `tauri dev`, the `dev` branch, PR previews | the `master` branch |

[tools/copy-prod-to-dev.mjs](https://github.com/Fx73/Dance-Corp/blob/master/tools/copy-prod-to-dev.mjs) refreshes the dev catalog from production. User data is never copied.

## CI/CD

GitHub Actions handle the whole pipeline:

- **Pull requests**: lint, web build, desktop build, and a Firebase preview channel for 7 days.
- **Push on `dev`**: patch version bump, then deployment to the dev project.
- **Pull request `dev` → `master`**: minor version bump.
- **Push on `master`**: deployment to production and a `vX.Y.Z` release tag.

The version is never changed by hand, except for a new major.

## Contributing

- `master` only holds released versions and is updated through pull requests from `dev`.
- Features start from `dev` on their own branch, and come back to `dev` through a pull request.
- Lint and build must pass before any commit.
- Code style, naming and layering rules are described in [CLAUDE.md](https://github.com/Fx73/Dance-Corp/blob/master/CLAUDE.md).

The [Documentation](https://github.com/Fx73/Dance-Corp/tree/master/Documentation) folder tracks the state of the project:

- [KNOWN_ISSUES.md](https://github.com/Fx73/Dance-Corp/blob/master/Documentation/KNOWN_ISSUES.md): bugs found and not fixed yet
- [MISSING_FEATURES.md](https://github.com/Fx73/Dance-Corp/blob/master/Documentation/MISSING_FEATURES.md): what the engine does not support yet
- [TO_VERIFY.md](https://github.com/Fx73/Dance-Corp/blob/master/Documentation/TO_VERIFY.md): changes waiting for a manual check
