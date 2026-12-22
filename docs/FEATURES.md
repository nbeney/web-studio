# Web Studio: Features

Web Studio is an HTML editor for kids. It is a single `index.html` file with no build step and no backend.

This document describes how the current page is meant to behave. Each statement should be testable.

## Layout
- Header: **WEB**STUDIO with a globe icon, **Open folder**, **Temporary workspace** and the current workspace description.
- Three panes: **Explorer**, **Code** and **Preview**.
- Footer: status messages on the left, license (CC BY-NC-SA 4.0) on the right.
- The active pane has an orange outline.
- On narrow screens the panes stack vertically.

## Workspaces
### Temporary workspace
- Opened by default, and saved automatically in the browser (IndexedDB). It survives a reload.
- Clearing site data erases it.
- Clicking **Temporary workspace** while already in it offers to reset it to the sample, after a confirmation.
- The sample contains `index.html`, `style.css`, `script.js`, `images/star.svg`, `images/smile.png`, `sounds/chime.wav` and `videos/sample.mp4`.

### Folder on the computer
- **Open folder** edits a real folder. Changes are written straight to disk.
- Needs the File System Access API (for example Chrome or Edge on desktop or Chromebook). The button is disabled elsewhere.
- The folder is not remembered after a reload.

When a workspace opens, its top-level `index.html` is loaded if there is one.

## Explorer
- File tree with folders first, then files, sorted by name.
- Icons (Lucide): folder / open folder, HTML `code-xml`, CSS `palette`, JS `rocket`, images `image`, audio `audio-lines`, video `video`, others `file`.
- Clicking a folder expands or collapses it. Clicking a file opens it.
- The header button, or a double-click on the header, minimizes or restores the pane.

### Menu
Open it with the **⋯** button on a row, a right-click, or the keyboard menu key.

| Item | Files and folders | Workspace root / empty space |
|---|---|---|
| New file, New folder | Yes | Yes |
| Copy, Rename, Delete | Yes | No |
| Paste (after a Copy) | Yes | Yes |

- New and pasted items go into the selected folder, or next to the selected file.
- A new file opens in the editor.
- Names cannot contain `/ \ : * ? " < > |` or repeat a name in the same folder.
- A pasted item with a taken name becomes `name copy`, `name copy 2`, and so on.
- A folder cannot be pasted into itself.

### Drag and drop inside the Explorer
- Drag onto a folder or the root to move.
- Hold Ctrl (or Alt/Option) while dropping to copy.
- A move onto an existing name is refused. A copy gets a new name.
- A folder cannot go into itself.
- Moving the open file keeps it open under its new path. Links in your code are not rewritten.

### Import, drop and export
- **Import** adds files, and unpacks `.zip` files, into the selected folder.
- Files, folders and zips can be dropped from the computer onto the Explorer.
- A confirmation appears before existing files are replaced.
- **Export** downloads the workspace as `webstudio-<name>.zip`.

## Code
- Header: `Code - <path>`, or `Code` when no file is open.
- Editable types: `.html .htm .css .js .json .txt .md .svg .xml`.
- Other media show "Not available: this file has no text to edit."
- Changes save automatically after half a second. Ctrl+S saves at once.
- Tab inserts two spaces.
- The broom button (or Ctrl+Shift+F) tidies HTML, CSS, JS, JSON, Markdown and SVG with Prettier.

## Preview
- Shows the last HTML page chosen in the Explorer, and updates as you type.
- Header: `Preview - <page title>` for a page (file name if there is no title), otherwise `Preview`.
- Local images, audio, video, stylesheets and scripts are loaded from the workspace.
- SVG files show as a picture while you edit their text. Pictures, audio and video show or play.
- Clicking a link changes only the Preview, never the editor:
  - a local page, picture or media file is shown;
  - a missing file shows "File not found";
  - a web or `mailto:` address shows a notice with a link that opens a new tab.
- **Back** returns through the links followed.
- The maximize button, or a double-click on the header, hides everything else. The same action or Esc restores.
- Pages run in a sandbox and cannot reach the editor or your files.

## Keyboard
On a Mac, Cmd works like Ctrl.

| Keys | Action |
|---|---|
| Ctrl+Shift+1 | Focus Explorer; again to minimize or restore |
| Ctrl+Shift+2 | Focus Code |
| Ctrl+Shift+3 | Focus Preview; again to maximize or restore |
| Ctrl+Shift+F | Tidy code |
| Ctrl+S | Save now |

With the Explorer focused:

| Keys | Action |
|---|---|
| Up / Down | Select previous or next; a file is opened |
| Right / Left | Expand / collapse (Left otherwise goes to the parent) |
| Enter | Expand or collapse a folder, open a file |
| Ctrl+C, then Ctrl+V or Ctrl+P | Copy, paste |
| F2 | Rename |
| Delete | Delete, after a confirmation |

## Dialogs
Names and confirmations use centered dialogs over a blurred page. Delete, reset and replace ask first, with Cancel focused.

## External dependencies
JSZip 3.10.1 (import and export of zips) and Prettier 3.3.3 (tidy) load from CDNs, so those features need a connection.
