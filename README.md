# Lark study configurations (GitHub Pages site 1)

This repository hosts the study configurations that the Lark browser extension loads.
Each study is one file named after its study code, e.g. `PILOT1.json` for the code `PILOT1`.
Lark fetches it from `https://<account>.github.io/<repository>/PILOT1.json`.

On every change, a GitHub Action checks all configuration files with Lark's own rules.
Only if all files are valid are they published. If something is wrong, the Action shows
the problem and the previously published files stay online, so running studies are never
broken by a typo.

Everything here is public: anyone can read the configurations (questions and settings).
They contain no participant data. Do not put anything confidential in them.

## One-time setup (about 10 minutes, in the browser)

1. **Create the repository.** On github.com: **New repository** → name it, e.g. `lark-configs`
   → **Public** → **Create repository**.
2. **Upload the files.** On the new repository's page: **uploading an existing file** (or
   **Add file → Upload files**). Drag in everything from this folder: `README.md`, `index.html`,
   `DEMO.json`, the folder `tools` and the folder `setup`. → **Commit changes**.
3. **Create the workflow.** **Add file → Create new file**. As the name, type
   `.github/workflows/publish.yml` (the slashes create the folders). Open `setup/publish.yml`
   from this folder, copy all of its content into the editor → **Commit changes**.
   (Files and folders starting with a dot are hidden on a Mac and often get lost when
   uploading, which is why this step is done in the browser.)
4. **Switch on GitHub Pages.** **Settings → Pages → Build and deployment → Source:
   GitHub Actions.**
5. **Publish for the first time.** **Actions → Check and publish configurations → Run workflow**.
   After about a minute the run shows a green tick.
6. **Test.** Open `https://<account>.github.io/<repository>/DEMO.json` in the browser.
   You should see the example configuration.
7. **Build Lark with this address** (in the Lark project, once):

   ```bash
   LARK_CONFIG_BASE_URL=https://<account>.github.io/<repository> npm run build
   ```

   Install or distribute the build in `.output/chrome-mv3`. In Lark, the study code `DEMO`
   now loads the example study. (`TEST` always uses the test configuration built into Lark.)

## Publishing a study

1. A researcher creates the configuration with the Lark configurator (GitHub Pages site 2)
   and sends you the file, e.g. `PILOT1.json`.
2. In this repository: **Add file → Upload files** → drag in the file → **Commit changes**.
   To replace a file, upload one with the same name.
3. Under **Actions**, wait for the green tick (about a minute). A red cross means the file was
   not published: click the run, then **check** – the log lists the problems in plain language.
4. Give participants the study code (`PILOT1`).

### Changing a running study

- **Always start from the last published file** (configurator → Open a file). It carries a hidden
  `studyId`; a file with the same study code but another `studyId` is refused as a different study.
- Every change needs a **new `version`** value. Lark adopts a configuration only when its
  version is new. The configurator sets a new version automatically on each download; the
  check here refuses a changed file that kept its old version.
- Lark checks for a new version at browser start and once a day.
- To stop a study, change its `period.end` (with a new version). Deleting the file does not
  stop Lark; it keeps the last configuration it loaded.

### Rules the check enforces

- The file name is the study code plus `.json`.
- The content is a valid Lark configuration (the same rules as in Lark and the configurator).
- A changed file has a new `version`.
- A study code belongs to the first study uploaded with it. A file with the same code but a different
  `studyId` is refused, and the running study stays online.

If an upload was refused because the code is taken, nothing new is published until you put the
original study's file back: open the file on GitHub → **History**, open the last good version,
download it and upload it again. Give the new study another code.

To free a code for good, delete its file (**Commit changes**), then upload the new study separately.
Do this only when nobody takes part in the old study any more: Lark in their browsers would switch
to the new one.

## Files

| File | Purpose |
| --- | --- |
| `*.json` | One study configuration per file; published |
| `index.html` | Short note for visitors of the site; published |
| `tools/validate-configs.mjs` | The check, generated from Lark's code (`npm run build:pages`); do not edit |
| `setup/publish.yml` | Content for `.github/workflows/publish.yml` (step 3) |
| `README.md` | This guide |
