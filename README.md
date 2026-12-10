<p align="center"><img src="src-tauri/icons/icon.svg" width="112" alt="Studigo icon"></p>

# Studigo

Studigo is a local-first desktop study prototype. Start with a course PDF, work through it page by page, and see what you have already covered.

## Try the prototype

- **Study a PDF:** import a document locally, extract text and open a page in the study room. Scanned pages can use local OCR.
- **Keep your place:** organize source material by subject and track coverage page by page.
- **Ask about a page:** configure an AI provider to request an explanation or ask a follow-up question. Image interpretation requires a compatible vision provider.

PDF is the primary workflow. Other sources, such as Word files, videos and links, can be listed in the library but do not yet have the same study pipeline. PDF parsing is local. With a cloud provider selected, AI requests may send extracted content to that provider.

## Run from source

Install Node.js and pnpm. For the desktop app, also install Rust and the [Tauri prerequisites](https://v2.tauri.app/start/prerequisites/).

```sh
pnpm install
pnpm dev
```

Open the URL printed by Vite for the browser preview. For desktop development, use `pnpm tauri dev`. `pnpm test` and `pnpm build` are the project's test and web build scripts. The bundled Whisper model can be fetched with `pnpm fetch-model`.

## Status and demo

This is an early prototype. Support for other source formats and step-by-step mathematical verification are areas for future development. No demo video or installer is linked from this README yet.

## Credits and license

Studigo reuses the shell and infrastructure of [Sprigo](https://github.com/ozerozdas/sprigo). The original author is credited in [LICENSE](LICENSE); the Studigo modifications are by Toukea Pessong Nestor Corneille. MIT licensed.
