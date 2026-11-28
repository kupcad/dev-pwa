# KupCAD IDE (kupcad.dev)

KupCAD in the browser, with a project of files: the tree of [`@kupcad/files`] beside
[`@kupcad/playground`] (the editor, the model, its parameters and exports, on the core compiled
to WebAssembly in a worker). The project is kept in the browser's private file system (OPFS), the
app works offline, and a browser can install it (a PWA). An Astro site of one page. Every push to
`main` publishes it to GitHub Pages once its checks and tests pass (`.github/workflows/deploy.yml`).

## How it works

* **Workspaces** (`src/components/Workspaces.svelte`, `src/lib/workspaces.js`): projects of their
  own, each a folder of the origin's private file system under `workspaces/` (OPFS has no
  namespaces), listed alphabetically. None is special: where there is none (a first visit, or
  storage cleared), one is made, `Default`, with the starter in it, as an example; that is the
  only time the starter is written by itself. New workspace… asks a name in a dialog
  (`NameDialog.svelte`: not empty, at most 64 characters, no `/` or `\`, not one there is in any
  case) and opens the new one, empty.
  An empty workspace offers New script, Upload files… and Add the example (the starter, its
  `main.kup` opened).
  Where there is another workspace, a row's menu in the tree has Copy to workspace… and Move to
  workspace… (a file, or a folder with all in it): a dialog (`TransferDialog.svelte`) picks another workspace and the folder there (the
  one it is in here, at first; made where it isn't), a name the folder has is asked about as an
  upload's is (Replace, Rename to the next free name, Cancel; `src/lib/transfer.js`), and a move
  removes it here once copied, the workspace saved first. A tab with that workspace open sees it
  at once.
  Picking one in the list saves the one open and opens it, on the file it had open last. The ⋯
  menu beside the list has the rest. Rename… and Duplicate… (named `<name> copy`)
  copy the one open's folder (OPFS has no rename; a rename in its case alone goes by a name of its
  own between, as a file system that ignores case would take the copy for the folder itself),
  save it first and open the result on the file it had open. Download .zip saves the one open as a zip of its files in a
  folder named for it (`src/lib/zip.js`: deflated with the browser's own `CompressionStream`, no
  library); Import .zip… makes a new workspace of a zip, named after the zip's file (a number
  added where the name is taken), its files with or without a folder of their own around them:
  the files the tree shows (scripts and the data they read) out of the folders it hides (hidden
  ones, `node_modules`, `target`), how many others were left out said under the files.
  A zip is refused where a path leaves its folder (`..`, absolute, a `\`), a file's CRC is wrong,
  or it holds more than 10 000 files or 256 MB. Delete… deletes the one open with its files, once
  a dialog confirms it (saying how many files and bytes that is), and opens the first in the list;
  the last workspace can't be deleted (its Delete… is greyed out). The URL names the workspace open (`#w=<name>`,
  URI-encoded, replaced, not added to the history): a page opens the one it names (else the one
  open last, else the first in the list), and opens another as the person changes it, so two tabs can work in
  two workspaces. A tab tells the others of a workspace made, renamed or deleted
  (`BroadcastChannel('kupcad-workspaces')`): they list them again at once, and one that has it
  open follows it (renamed: opened by its new name, what wasn't saved yet saved there; deleted:
  the first in the list opened, which says so). The page coming back to the front lists them again too, for a
  browser that says nothing.
* **The project** (`@kupcad/files`' `Project` over `src/lib/opfs.js`): the workspace open's folder,
  the first visit's given the starter (`src/lib/project.js`: `main.kup` importing
  `parts/tray.kup`). The tree makes scripts and folders (its bar, a row's menu), renames
  and deletes them, takes files into a folder (dropped on its row from the system's file manager, or
  Upload Files…: scripts and the files scripts read; a name the folder has asked about, Replace,
  Rename to the next free name or Cancel) and downloads a file (Download), each from a row's
  right-click menu (`@kupcad/files`' `ContextMenu`), the questions in its `AskDialog`. Under the files, a problem until it is
  dismissed, else what the origin's storage holds of what the browser allows
  (`navigator.storage.estimate()`, `src/lib/storage.js`), with "May be cleared if space runs low"
  where the browser doesn't persist it (`persisted()` false; its tooltip says installing the app
  usually keeps the files, and Download .zip keeps a copy); said again a moment after a change,
  nothing said where a browser doesn't. Files dropped
  anywhere else are refused, not opened in the IDE's place. A rename is a copy, then a removal: no
  rename is in every browser's OPFS. The first write asks the browser to keep the project when it
  frees space (`navigator.storage.persist()`).
* **A script open** (`src/components/Ide.svelte`): opened in the playground as a document of its
  own, its undo history kept while another is shown, with the files of its folder and the folders in
  it for what it imports, by their paths from the script's folder (as `kupcad` run in that folder
  reads them: `../` reaches nothing). It runs again when those files change, each read again only
  once its size or time written changed. A JSON file (a package's `kupcad.pkg.json` and `kupcad.pkg.lock`,
  data a script imports) opens there too, highlighted and its syntax errors marked, with nothing
  run. A file is saved half a second after each change, and at once with ⌘S (Ctrl+S); the page asks
  before it closes on one not saved yet. The page coming back to the front reads the project again:
  another tab's change to a script is taken where this one has none unsaved, and offered above the
  editor where it has (Take theirs, Keep mine).
* **Offline** (`integrations/service-worker.js`, `worker/service-worker.js`): once the site is
  built, an Astro integration writes `dist/sw.js`, the worker's code after the URL of every file
  of the build and their version (a hash of their paths and contents). Installed, the worker
  caches them all and answers each request for one, and any navigation, from the cache. A new
  build is a new worker, which waits until the header's Update says to take over
  (`src/lib/updates.js`), and the page reloads on it. A browser looks for one as a page loads; a
  page left open (an installed app's window) looks again as it comes back to the front, and every
  hour it stays there.
* **Installable**: `public/manifest.webmanifest`, the icon (`public/icon.svg`, the website's)
  and its PNGs (`public/icons/`, drawn by `pnpm icons`, `scripts/make-icons.js`).
* **The header** (`src/components/Header.astro`): the website's frame and font, small, with the
  docs' and the website's links (`src/site.js`).

## Commands

Requires the Node version in [`.tool-versions`](.tool-versions) and pnpm (12 or later).

```sh
pnpm install
pnpm dev               # astro dev: the IDE as you change it (no service worker)
pnpm build             # dist/, sw.js with it
pnpm preview           # dist/ served, the service worker working
pnpm check             # lint, fmt:check, astro check, svelte-check, and the worker's own types (worker/tsconfig.json)
pnpm lint              # oxlint
pnpm fmt               # oxfmt, and prettier for .svelte and .astro: what `fmt:check` checks
pnpm test              # Vitest: OPFS, workspaces and copies between them (over a stand-in in memory), zips, storage, the project, the worker's build, updates; the workspaces' components under jsdom
pnpm exec playwright install chromium   # once: the browser the next one drives
pnpm test:browser      # Playwright: the site built and driven in Chromium, offline too
pnpm icons             # public/icons/ from public/icon.svg
```

pnpm installs no version published less than a day ago; `@kupcad/*`, KupCAD's own, are taken
as soon as they are released (`pnpm-workspace.yaml`).

Served from `dist/` as static files, over HTTPS (a service worker and OPFS need a secure origin;
localhost is one). GitHub Pages serves every file with ten minutes of HTTP caching, which a new
build doesn't wait out: a browser asks for `sw.js` itself past its HTTP cache, and the worker
caches a build's files from the server (`cache: 'reload'`).

## Packages not yet released

The IDE installs `@kupcad/*` from npm. To try a change in one before it is released, pack it in
the monorepo (`pnpm pack`, in `packages/kupcad-<name>`) and install the tarball here
(`pnpm add path/to/kupcad-<name>-<version>.tgz`), then put the range back before committing.

[`@kupcad/files`]: https://github.com/kupcad/kupcad/tree/main/packages/kupcad-files
[`@kupcad/playground`]: https://github.com/kupcad/kupcad/tree/main/packages/kupcad-playground
