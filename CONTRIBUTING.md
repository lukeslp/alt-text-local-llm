# Contributing

I use npm and the checked-in `package-lock.json`. See [README.md](README.md) for setup, privacy details and current build limits.

```sh
npm ci
npm start
npm run lint
```

Renderer components and state live in `src/`. Electron starts from `src/main/main.js`, its bridge lives in `src/preload/preload.js`, and `scripts/installer.js` handles Ollama installation and model pulls. Restart Electron after changing main-process or preload code.

I ask for a short description of the change and how it was checked. Test image upload, generation, editing, copy and export when touching those paths. Use synthetic images and descriptions in shared examples. Keep credentials, personal captures and local configuration out of commits.

Packaging needs work before release: see the entry point, resource path, installer include and icon pipeline limits in the README. There is no automated test suite yet.
