# Globe Playground: notes for Claude

Read this first in every session. It records how the owner wants work done, plus the decisions made so far.

## Project
- Main game: `Globe_Playground_v211_export_bake_switch (1).html`, a single-file three.js r128 game. `index.html` is the start page.
- Live site: GitHub Pages serves `main` (anonymous1testing-max.github.io/Globe-Playground). The game is also embedded on the owner's Blogger site (Los Star System, "Creator Lab" tabs) through an iframe with `allow-downloads`.
- `super-enhancer.html`: the standalone planet-texture enhancer (WPC-Labs tool). It is built from sources in a scratch folder (`build.py` joins `ui_head.html` + `ui_tail.html` + `core.js` + `engine2.js` + tiles). If the scratch folder is gone, edit the built HTML directly.
- `blogger/`: Blogger theme work. It is listed in `.git/info/exclude` and is never committed.
- Version tags in commit titles count up (v272, v273, v274, v275…). Code comments mark changes with `/* vNNN: ... */`.

## Rules from the owner (always follow)
- **Never merge to `main` without the owner's explicit OK** ("merge" / "yes" means merge). Ask again for every new change.
- **Always test in a real browser (Playwright + three.js) before asking to merge.** Phone size 412×860 matches the owner's Android phone. Reproduce the bug on the old build first, then show the fix works.
- Physically accurate simulator: nothing may change just because the camera moves.
- Keep the owner's email private. No model names or IDs in commits, code or PRs.
- The owner is careful about usage: work efficiently, don't spawn agents unless asked.
- Develop on branch `claude/earth-volumetric-clouds-t4ug65`; commit and push when done.
- Merge procedure: create the PR with `gh api repos/anonymous1testing-max/Globe-Playground/pulls -f title=... -f head=<branch> -f base=main -F body=@file`, merge with `gh api -X PUT .../pulls/N/merge -f merge_method=merge`, then fast-forward the branch to `origin/main` and push it.
- Explain results in plain words; the owner tests on a phone through Blogger.

## Speculator Mapper Editor: two copies, keep them in sync
- **WPC-Labs tool (main copy):** the standalone `speculation_map_editor.html` (title "Planet Specular Mapper", "Speculation Mapper"). The owner maintains it and sends updates.
- **Globe Playground copy:** embedded in the game as base64 in `window.__SME_B64` (script `sme-src`), opened in an iframe by script `sme-js`.
- **Whenever the owner updates or adds features to the WPC-Labs file, port the same changes into the Globe Playground copy.** Do it by taking the new WPC file as the base and re-applying the Globe Playground extras below, then re-encoding it into `__SME_B64`.
- Globe Playground extras (only in the embedded copy):
  - title "Speculator Mapper Editor" and the "✕ Close editor" button (`#smeClose`);
  - "📥 Collect" button beside every 💾 PNG button (`smeCollect(type)`), which saves the map into the globe's Speculator maps (max 4096 px wide);
  - "📖 Read me" button (`#smeReadme`) and dialog (`#smeRm`, z-index above the editor's `#app`, which is 9,999,999) explaining the Globe Playground version;
  - bridge script `sme-bridge`: postMessage `ready` / `close` / `collect` to the globe, and it receives `{sme:'load', file}`;
  - on open, the globe sends the planet's texture automatically: the original upload from IndexedDB key `S.body` (full resolution, no compression), or a lossless PNG of `bt.img` for built-in worlds. It is re-sent only when the texture changes.
- When testing the editor offline, route three.js, OrbitControls and Tailwind to local copies; otherwise the editor's main script fails (it loads them from CDNs).

## Saving (v268–v273)
- The bottom-right 💾 (`#sv260`) opens the **Save & load** window (`#sl271`): 5 slots (Save game / Load game) plus "File on this device": Save to device (`globeExport()`), Import saved system, Delete. The old top 💾 (`#spBtn`) is retired. The orange dot on the bottom-right 💾 means unsaved changes.
- `globeExport` uses `gxBusy` / `gxRun`: a user tap always takes over a stuck run, automatic runs wait or skip, and ✕ frees it. `nf()` and `blobOK` have timeouts so nothing hangs.

## Collected specular maps (v274)
- Index in localStorage `ls3d_speclib`, files in IndexedDB as `lib:spec:<id>` (+ `:t` thumbnail). If the index is lost, the picker rebuilds label, size and preview from the files (`fixPrev`).

## Other decisions
- The Atmosphere row in the planet settings list uses the old ring SVG icon. The globe-picture logo stays only on the Atmosphere on/off switch inside that row (v272).
- Super Enhancer v7 (merged): "Send to Lab" 3D room, seam agent (offset ramps + patch rebuild), pole cap rebuild, Tissot / equirectangular checks, normal maps, 2K–16K output, upload gate for non-flat maps, never-repeating generated text.
- Open older ideas (not requested recently): "Create planet: full features + solar system"; GLB preview live sliders / night-side rotation / Christmas glow toggle.
