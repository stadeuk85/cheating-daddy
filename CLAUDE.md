# CLAUDE.md — AI Assistant Guide for cheating-daddy

## Project Overview

`cheating-daddy` is an Electron desktop application (v0.7.0) that captures screen and audio in real time and sends them to an AI provider for contextual suggestions. It is a fork of [`sohzm/cheating-daddy`](https://github.com/sohzm/cheating-daddy) and targets macOS primarily, with partial Windows and Linux support.

The codebase is plain JavaScript using [Lit](https://lit.dev/) (web components) for the UI, and Electron Forge for packaging and distribution.

---

## Repository Layout

```
cheating-daddy/
├── src/
│   ├── index.js           # Electron main process — window creation, IPC handlers
│   ├── index.html         # HTML shell that loads the Lit component tree
│   ├── preload.js         # Electron preload (currently empty; reserved for context isolation)
│   ├── storage.js         # JSON-based persistence layer (config, credentials, history)
│   ├── audioUtils.js      # PCM/WAV audio utilities
│   ├── components/
│   │   ├── app/
│   │   │   ├── CheatingDaddyApp.js  # Root LitElement component; manages routing and sidebar
│   │   │   └── AppHeader.js
│   │   ├── views/
│   │   │   ├── MainView.js          # Primary capture + AI response view
│   │   │   ├── AssistantView.js
│   │   │   ├── CustomizeView.js
│   │   │   ├── AICustomizeView.js
│   │   │   ├── OnboardingView.js
│   │   │   ├── HistoryView.js
│   │   │   ├── HelpView.js
│   │   │   ├── FeedbackView.js
│   │   │   └── sharedPageStyles.js
│   │   └── index.js       # Re-exports all components
│   ├── utils/
│   │   ├── gemini.js      # Google Gemini API session management + multimodal input
│   │   ├── cloud.js       # WebSocket client for proprietary cloud AI provider
│   │   ├── localai.js     # Ollama / local LLM integration
│   │   ├── prompts.js     # System prompts and per-profile configurations
│   │   ├── window.js      # BrowserWindow creation, global shortcuts, keybind management
│   │   ├── windowResize.js
│   │   └── renderer.js    # Screen + audio capture (desktopCapturer, MediaRecorder)
│   └── assets/            # Bundled vendored libraries, icons, onboarding SVGs
├── forge.config.js        # Electron Forge: makers, signing, native unpacking
├── package.json
├── .prettierrc
├── .prettierignore
├── entitlements.plist     # macOS code-signing entitlements
├── AGENTS.md              # Developer strategy, roadmap, standards
└── README.md
```

---

## Tech Stack

| Layer | Technology |
|---|---|
| Desktop shell | Electron 30 |
| Build/package | Electron Forge 7 |
| UI framework | Lit 2.7.4 (LitElement web components) |
| Markdown rendering | marked 4.3.0 |
| Syntax highlighting | highlight.js 11.9.0 |
| AI — primary | Google Gemini (`@google/genai` ^1.2.0) |
| AI — cloud | Custom WebSocket provider (`ws` ^8.19.0) |
| AI — local | Ollama SDK ^0.6.3 |
| Local inference | HuggingFace Transformers ^3.8.1 + ONNX Runtime |
| Package manager | npm |
| Code formatting | Prettier (via `.prettierrc`) |

---

## Common Commands

```bash
npm install        # Install dependencies
npm start          # Launch app in development (electron-forge start)
npm run package    # Package without making distributable
npm run make       # Build distributable (DMG, exe, AppImage…)
npm run publish    # Publish release
npm run lint       # No-op — prints "No linting configured"
npx prettier --write .   # Format all source files
```

> **No automated test suite exists yet.** `npm test` is not wired up. After any change, verify the app starts with `npm start`.

---

## Code Style

Enforced by Prettier (`.prettierrc`):

- **Indent**: 4 spaces (no tabs)
- **Print width**: 150 characters
- **Quotes**: single quotes
- **Semicolons**: yes
- **Trailing commas**: ES5 style
- **Arrow parens**: omit when single parameter (`x => x`)
- **Line endings**: LF

Run `npx prettier --write .` before committing. `src/assets/` and `node_modules` are excluded via `.prettierignore`.

---

## Architecture Conventions

### Electron IPC

- All IPC handlers are registered in `src/index.js` (main process) using `ipcMain.handle()`.
- Channel names use kebab-case with a namespace prefix, e.g. `storage:get-config`, `storage:set-preferences`.
- The preload script (`src/preload.js`) is currently empty. Context isolation is **disabled** (`contextIsolation: false`) — this is a known TODO; do not remove or route around the preload without enabling isolation first.

### UI Components (Lit)

- All views are `LitElement` subclasses in `src/components/views/`.
- Styles are written as tagged template literals (`css\`...\``) inside each component file — no separate CSS files.
- CSS custom properties are set on `index.html` for theming and font sizing.
- Route/view switching is managed by `CheatingDaddyApp.js` via a property (`currentView`).
- Shared styles live in `sharedPageStyles.js` and are mixed into view components.

### Storage

`src/storage.js` provides a synchronous JSON-file persistence layer. Files are stored in the OS config directory:

| OS | Path |
|---|---|
| macOS | `~/Library/Application Support/cheating-daddy-config/` |
| Windows | `%APPDATA%\cheating-daddy-config\` |
| Linux | `~/.config/cheating-daddy-config/` |

Key files:

- `config.json` — onboarding flag, layout, configVersion
- `credentials.json` — `apiKey` (Gemini), `groqApiKey`
- `preferences.json` — profile, language, audio mode, transparency, font size, etc.
- `keybinds.json` — custom keyboard shortcuts
- `limits.json` — daily API usage tracking by model
- `history/YYYY-MM-DD-HH-mm-ss.json` — session transcripts

### AI Providers

There are three provider paths; selection happens at runtime via stored preferences:

1. **Gemini** (`src/utils/gemini.js`) — default; uses the live API session with multimodal input (audio chunks + screenshots). Requires `apiKey` in credentials.
2. **Cloud** (`src/utils/cloud.js`) — WebSocket connection to a proprietary backend.
3. **Local / Ollama** (`src/utils/localai.js`) — HTTP calls to a local Ollama instance (`ollamaHost`, default `http://127.0.0.1:11434`).

### Audio Pipeline

- Capture uses `desktopCapturer` + `MediaRecorder` (Web Audio API) in `src/utils/renderer.js`.
- On macOS a bundled native binary (`src/assets/SystemAudioDump`) captures system audio.
- Audio is collected as PCM chunks and sent to the active AI provider on a timer.
- Sample rate: 24 kHz (default). Gemini expects raw PCM; debug storage converts to WAV.

### Global Shortcuts & Window

- `src/utils/window.js` registers global shortcuts via Electron's `globalShortcut` API.
- Keybinds are loaded from `keybinds.json` and can be reconfigured through the UI.
- The window is frameless and supports transparency; `backgroundTransparency` (0.0–1.0) is a stored preference.

---

## Platform Notes

| Platform | Status | Notes |
|---|---|---|
| macOS | Primary | SystemAudioDump binary for system audio; code signing/notarization partially disabled |
| Windows | Supported | Uses Electron's built-in capture |
| Linux | Partial | "kinda, don't use, just for testing rn" (README) |

Platform guards use `process.platform` (`'darwin'`, `'win32'`, `'linux'`).

---

## Security Considerations

- **Context isolation is disabled** — this is temporary. Do not add new `require()` calls or Node.js APIs in renderer code unless they are properly bridged through preload + IPC.
- **IPC parameters are not fully validated** — sanitise inputs when adding new IPC handlers.
- **Credentials are stored in plain JSON** — never log or expose `credentials.json` contents.
- Electron's `webSecurity` is enabled; do not disable it.

---

## Active Development Direction

The codebase is being gradually migrated. When adding new files or significant new features:

- **TypeScript preferred** — use strict mode, avoid `any`, prefer explicit interfaces.
- **React (future)** — new UI components will eventually use React 19 with functional components, hooks, and error boundaries.
- **shadcn/ui** — UI rebuild will use shadcn components under `src/components/ui/`; add via `npx shadcn@latest add <component>`.
- **Path alias** — new modules should use the `@/` prefix for imports from `src/`.
- **Tests** — every new feature needs tests once Jest is added (`npm test`).

---

## Merge & Commit Conventions

- Upstream PRs from `sohzm/cheating-daddy` are cherry-picked.
- Prefer short, scoped commit messages: `feat:`, `fix:`, `chore:`, `refactor:`.
- After merging upstream changes, confirm `npm install && npm start` still works.
- Run `npx prettier --write .` before every commit.

---

## Roadmap (Aspirational)

1. Local speech-to-text via `whisper.cpp` (16 kHz, GPU-accelerated).
2. Full dual-stream audio capture (microphone + system) cross-platform.
3. Speaker diarization via tinydiarize (`[SPEAKER_TURN]` marker parsing).
4. Voice Activity Detection to skip silent segments.
5. Note storage and meeting association.
6. Jest + React Testing Library test suite.
7. Full UI rebuild with shadcn/ui + React 19 + TypeScript strict mode.
8. Enable Electron context isolation.
