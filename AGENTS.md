# AGENTS.md

## Cursor Cloud specific instructions

### Project overview
Braille Reader is a Vue 2 SPA (no backend) that translates Braille dot patterns into text. All logic is client-side. There are no automated tests in the repository.

### Node version requirement
This project requires **Node.js 16** (LTS Gallium). The `node-sass@5` dependency cannot build on Node 18+. Use `nvm use 16` before running any npm commands. The update script handles this automatically.

### Key commands
- `npm run serve` — starts the webpack-dev-server on `http://localhost:8080/`
- `npm run build` — production build into `dist/`
- `npm run lint` — ESLint via Vue CLI (zero config needed, uses `package.json` eslintConfig)

### Dependency install caveat
Run `npm install --ignore-scripts` to skip the `node-sass` native build. The project has Dart Sass (`sass`) as a separate dependency, and `sass-loader` picks it up correctly. The native `node-sass` binary is not required.

### No tests
There are no test files or test frameworks configured. `npm run lint` is the only automated check available.
