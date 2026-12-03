# Alt Text Generator

I’m building an Electron and Vue desktop app that drafts image alt text through Ollama. It supports image uploads, streaming descriptions, editing, copy and export, and display settings. This is an unfinished project.

## Run from source

Use Node.js 20 or later and npm. Install [Ollama](https://ollama.com) and a vision model, then start its server:

```sh
ollama pull llava
ollama serve
```

In another terminal:

```sh
git clone https://github.com/lukeslp/alt-text-local-llm.git
cd alt-text-local-llm
npm ci
npm start
```

Dependency installation and model downloads require internet access. `npm start` launches Vite on port 5173 and Electron. Renderer changes reload automatically; restart Electron after changing the main process or preload bridge.

Choose a model in the app, upload a PNG, JPEG, GIF or WebP image, then review the description before copying or exporting it. I use the setup wizard or Settings to change the Ollama URL. The default is `http://localhost:11434`; a remote server URL is saved in browser local storage. Remote connections must permit requests from the app's origin.

## Configuration and privacy

The active app uses Ollama only and requires no API token. Hugging Face support is not implemented. Do not put credentials in `VITE_*` variables: Vite embeds them in renderer code.

Images and prompts are sent to the configured Ollama server. They stay on the device only when that server is local. A remote server receives them over the configured connection; use a server and connection you trust. The current client does not provide authentication headers.

The interface requests fonts from Google Fonts, Google’s font asset service and CDNFonts. The footer links to this repository and Ollama. The setup flow can download the Ollama installer and pull models when requested. On Windows, it opens the Ollama download page for manual installation.

Optional macOS signing credentials are read from environment variables by the notarization hook. `.env.example` lists placeholders; export the values into the build process environment. That hook does not load an env file automatically. Local env files are ignored and must stay private.

## Development and build limits

```sh
npm run lint
npm run build
```

`npm run build` runs the existing icon prebuild script and Vite build. The prebuild requires macOS tools (`sips` and `iconutil`). `npm run generate-icons` is a separate Sharp-based generator used by CI. I have not validated either icon pipeline or a packaged application.

Packaging is unfinished: `package.json` and `electron-builder.json` contain conflicting configuration, the configured entry point and packaged resource paths disagree, and the Windows configuration references a missing `build/installer.nsh`. The `electron:build:*` scripts are experimental until those issues are resolved. I do not provide verified installer instructions here.

There is no automated test suite. Model output can invent details or omit relevant information; I review it before use. Platform installation flows and model detection also need testing.

## License

I distribute the code under the [MIT license](LICENSE). Downloaded models and externally served fonts have their own licenses.
