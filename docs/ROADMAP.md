# Web Studio: Roadmap

Status: `[ ]` open, `[x]` done, `[?]` needs a decision.

## Documentation
- [x] `docs/FEATURES.md`
- [x] `docs/ROADMAP.md`
- [ ] `README.md`: purpose, run, deploy to GitHub Pages, browser support, license
- [ ] `docs/GUIDELINES.md`: pedagogical and design rules
- [ ] `docs/ARCHITECTURE.md`: single file, storage modes, preview sandbox, path resolution, CDNs
- [ ] `docs/TESTING.md`: running tests, what is mocked, manual checks
- [ ] `CLAUDE.md` / `AGENTS.md` (optional): rules for AI coding assistants
- [?] `LICENSE`: choose a software license for the code (CC licenses are not recommended for software)
- [ ] Third-party notices: Lucide, JSZip, Prettier

## Testing (Playwright)
- [ ] `package.json` and config with a local `webServer`; Chromium, Firefox, WebKit
- [ ] Serve JSZip and Prettier locally by intercepting CDN requests
- [ ] Replace `showDirectoryPicker` with an OPFS folder (Chromium)
- [ ] Workspaces: sample, persistence after reload, reset
- [ ] Explorer: menu, keyboard, create, rename, delete, copy, paste, move
- [ ] Import, simulated drop, export (inspect the zip)
- [ ] Code: auto-save, tidy, syntax error message
- [ ] Preview: assets, links, Back, titles, maximize, sandbox
- [ ] Run on GitHub Actions
- [ ] Manual checklist: real drag from the computer, shortcut clashes, touch

## Bugs and limitations
- [ ] Import or drop over the open file inside a collapsed folder may leave old text in the editor, which the next save writes back (found by reading the code; reproduce first)
- [ ] `url(...)` inside CSS is not resolved in the preview
- [ ] Real folder: outside changes do not refresh the tree
- [ ] Real folder: not remembered after a reload
- [ ] Rename and move copy then delete, so a failure can leave duplicates
- [ ] Large media is embedded as data URLs, which is slow and memory-heavy

## Browser and device support
- [ ] Test in real Chrome, Edge, Firefox, Safari and on a Chromebook
- [ ] Touch: long press, drag and drop, "Move to…" menu item
- [?] Ctrl+P as paste (it replaces the browser's Print in the Explorer)

## Later ideas
- [ ] CodeMirror: highlighting, line numbers; auto-close and autocomplete off by default
- [ ] "Check my code" with plain-language messages (HTMLHint, Acorn)
- [?] Optional W3C validation (privacy of kids' code)
- [ ] Import from a URL or a public GitHub repository
- [ ] "Load a lesson" starter projects
- [?] Drag a single file out to the computer (Chromium only)
