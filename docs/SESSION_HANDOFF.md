# Session handoff

Newest entry at the top. Keep only the last 5 entries here. Move older
entries to `docs/SESSION_HANDOFF_ARCHIVE.md`.

This file is the shared progress record for Claude Code, Grok Build CLI,
and Codex CLI. Update it at the end of every session.

© Mark Hawksworth. All rights reserved.

---

## 2 December 2026 (Europe/London) — Claude Code (Session 30)

- **Tool:** Claude Code
- **Model:** Claude Sonnet 5.5 (`claude-sonnet-5-5`)
- **Brief:** Mark's pasted Session 30 brief: `notes/note_12.txt` proposal 1 only (Make Batch rename easier to review), on the 3.14 checkout. Implementation only: `VERSION`, launcher banner and release headers unchanged; no release number assigned.
- **Branch / commit:** main, local commit `feat: make Batch rename previews easier to review`; not pushed, not tagged

### Done this session

- Engine: `changed_spans(before, after)` compares word by word (`difflib` on word, space and punctuation pieces) and returns the changed spans in each text, so a changed word is marked whole and a name changed in several places gives several spans. It serves every mode (replace, prefix, suffix, regex) without re-running the rule.
- GUI: `BatchPreviewModel` gives Current and Proposed a `SPANS_ROLE` (cached per row) and an accessible text of the value plus the changed words; the whole-cell colour and bold are gone. New `ChangeSpanDelegate` paints the spans bold and coloured, struck through in Current and underlined in Proposed (the non-colour cue); display text is unchanged. New last column Source file and line: in-cell text only when the entity has more than one override for that slot; the tooltip keeps file and line on every row and now shows it under the changed text.
- Tick retention: `refresh_preview` remembers changed, unticked rows keyed by (line, current, proposed) and re-unticks the same key after a refresh; a new or different proposal gets the usual tick. Tick all / Untick all / Invert count as explicit as they set `included`.
- Choices made where the brief was silent: word-level spans, strikethrough/underline as the cue, the Source column as the last column (existing column numbers unchanged), shown only for shared fields.
- Documents: user guide (Select similar names and batch rename section); CHANGELOG (Unreleased); this entry (Session 25 moved to the archive); `notes/release_handoff.md`.
- Tests: new `Session30BatchReview` (6), failing first (5 red). Targeted run `Session15BatchRename`, `Session16`, `Session17`, `Session30`: 71 tests OK (includes the 150% display fit check). The 4,300-entity timing is inside the new class. Full suite not run (Eve runs it).

### Publication - Eve, 2 December 2026

- Published as GitHub Latest after Mark's explicit approval, at 20:03 Europe/London on 2 December 2026. Annotated tag `v3.15` points to release commit `f589ae1`. Windows exe: 49,180,844 bytes, FileVersion/ProductVersion 3.15. GitHub Latest asset size and SHA-256 `3f0a8e2e1387a8691795500450f9210c2698ac35f56b582872f70e4b769f49f8` match the local build. Full suite: 473 passed in 105.911 seconds, none skipped. Executable not launched. Private instruction files remain ignored and untracked.

### Eve release preparation - 2 December 2026

- Reviewed `b70c4a0` against note 12 proposal 1: in scope, no private files, no playthrough details, licence and headers intact. No blocking code issues.
- Source, launcher banner and release documents synchronised to 3.15; the release is prepared locally and not published. Wording fixes: the user guide names the column by its header (Source file and line); the CHANGELOG says the tooltip still uses the older single-range method.
- Known limitations (also in the release notes): the tooltip's changed text can disagree with the word marks; long names are clipped, not elided; a screen reader may read quote marks around changed words. The marks have not been checked with real text on the desktop (the offscreen font shows boxes).
- `Session7Speed` (one-second cap on loading both live files) is sensitive to machine load: it failed in two earlier full runs (load 1.08 s and 1.18 s) while other programs were busy, and failed the same way on the released 3.14 source at the same time, so it is not a Session 30 regression. The final full run, with Hawkeye quiet, passed.
- Full offscreen Windows suite: 473 tests passed in 105.911 seconds, none skipped. Log stays in ignored notes/full_suite_3.15.log. Python 3.11.1 with PySide6 6.12 now lives under D:\AppData\Local\Programs\Python\Python311. The launcher and the build script now prefer that Python (`fix: point launcher and build script at the relocated Python 3.11`).

### In progress

- Nothing.

### Next steps

- Proposals 2, 3 and 4 of note 12 remain; release numbering is for Mark and Eve.

### Known issues or blockers

- None found. The offscreen font renders text as boxes, so the marks were checked by painting once and by the model tests, not by reading the text; a quick look on the desktop is worthwhile.

### Files touched

`fm_name_editor.py`, `tests/test_engine.py`, `CHANGELOG.md`, `docs/SESSION_HANDOFF.md`, `docs/SESSION_HANDOFF_ARCHIVE.md`.

---

## 28 November 2026 (Europe/London) — Claude (Session 29)

- **Tool:** Claude (claude.ai chat, working on this PC through Desktop Commander)
- **Model:** Claude Opus 5.5 (`claude-opus-5-5`)
- **Brief:** Mark's request in chat: a tray icon using `icon\football.ico`. No session brief, and not a session from the private roadmap. Implementation only: the version stays 3.13.
- **Branch / commit:** main, this local commit `feat: add a tray icon with Show, Minimise to tray and Quit`; not pushed, not tagged

### Done this session

- Checked first: `ICON_FILE` was already `icon/football.ico`, set as the application icon through `resource_path` (which also covers the PyInstaller build); there was no tray icon, no `changeEvent`, and nothing about the tray in the settings.
- GUI: `build_tray` makes a `QSystemTrayIcon` from the window icon (falling back to `resource_path(ICON_FILE)`), tooltip `APP_NAME VERSION`, and its own `tray_menu`: `tray_show_act` (Show FM Name Editor), `tray_minimise_act` (Minimise to tray, checkable, off by default) and `tray_quit_act` (Quit). It is shown only when `QSystemTrayIcon.isSystemTrayAvailable()` and the icon was found (`tray_available`); the icon and actions exist either way, so the tests use them offscreen. A click or double-click (`tray_activated`) calls `show_from_tray`. `changeEvent` hides the window to the tray after a minimise, through a zero-time timer (`hide_to_tray`), only when the tray is available and the option is on; the notice shows once a run. `quit_from_tray` brings the window back first, then calls `close()`, so `closeEvent` and `confirm_discard` ask about unsaved changes as before; `closeEvent` hides the icon on accept.
- Settings: `clean_view` keeps `"tray"` (a bool, dropped otherwise); `remember_view` stores it and `restore_view` puts it back (default off). No settings file format changed for older files.
- Nothing else moves: the tray actions have no keys and are on no window menu, so `self.menus`, `palette_commands`, `shortcut_rows`, the View menu and every key are unchanged. No new package.
- Documents: a new user guide section, The tray icon (`USER_GUIDE`); CHANGELOG (Unreleased); this entry; Session 24 moved to the archive.
- Tests: new `Session29Tray` (5): the icon, tooltip and menu (and the View menu and palette unchanged, and the guide section); minimise hides to the tray and a click or double-click brings it back, with the notice once; minimise stays on the taskbar when the option is off or there is no tray; the choice survives a reopen (and `clean_view` drops a non-bool); Quit with unsaved changes asks from a visible window, Cancel keeps the editor open and Discard closes it and the icon. Against the 3.13 code all 5 fail (the tray attributes do not exist).
- Targeted runs, offscreen, one process at a time, all passing: `Session29Tray` (5) in 9.4 s; with `WindowSmoke`, `Session7Window`, `Session8Engine`, `Session9Settings`, `Session9Window`, `Session14Visual`, `Session19Engine`, `Session19IdColumn`, `Session20Cadence`, `Session27View` and `Session28Sidebar` (65) in 16.2 s; `Session29Tray` with `Session14Visual` after the guide section (18) in 3.6 s; `Session7Speed`, `Session20Speed` and `Session21Speed` (3) in 7.3 s. Desktop check (not offscreen): the tray is available, the icon is visible with sizes 16 to 256, the menu reads Show FM Name Editor, Minimise to tray, Quit, and the icon goes when the window closes. Full suite not run (Eve runs it).

### Publication - Eve, 28 November 2026

- Published as GitHub Latest after Mark's explicit approval. Annotated tag `v3.14` points to release commit `fa06f95`. Windows exe: 49,142,797 bytes, FileVersion/ProductVersion 3.14. Fresh download matches local build and GitHub SHA-256 `0b8f10100a904eaf064d9e5b6513bb5cf1535c7ac71dd802f950c891a9e08deb`. Full suite: 467 passed in 90.699 seconds, none skipped. Executable not launched. Private instruction files remain ignored and untracked.

### Eve release preparation - 28 November 2026

- Source, launcher banner and release documents synchronised to 3.14; the release is prepared locally and not published.
- Full offscreen Windows suite: 467 tests passed in 90.699 seconds, none skipped. Log stays in ignored notes/full_suite_3.14.log.
- AGENTS.md and CLAUDE.md remain ignored and untracked. Proprietary licence and copyright preserved.
- Building the Windows executable without launching it. Push and publication await Mark's explicit approval.

### In progress

- Nothing.

### Next steps

- Eve: review, run the full suite once, and prepare the next release with Mark's approval (version, launcher banner, the three headers, the dated CHANGELOG section, README, tag, exe).

### Known issues / blockers

- None found. By design, Minimise to tray is only on the tray icon's menu (the View menu, the palette and the keys were left unchanged); the tray needs a notification area, and without one minimising behaves as before. The private `roadmap.md` and `memory.md` were not read or changed: this was not a roadmap session.

### Files touched

- `fm_name_editor.py`, `tests/test_engine.py`, `CHANGELOG.md`, `docs/SESSION_HANDOFF.md`, `docs/SESSION_HANDOFF_ARCHIVE.md`

---

## 26 November 2026 (Europe/London) — Claude Code (Session 28)

- **Tool:** claude (Claude Code)
- **Model:** Claude Opus 5.5 (`claude-opus-5-5`)
- **Brief:** the Session 28 brief for release 3.13 (inspector and sidebar), pasted by Mark, building on note 10 sections 2 and 3. Implementation only: the version stays 3.12.
- **Branch / commit:** main, this local commit `feat: compact the inspector and organise the sidebar`; not pushed, not tagged

### Done this session

- Stage 0, checked first: each inspector field stacked On disk, Proposed, a counter, the file and line, and the raw line; the Illustrative card had three framed boxes; File sections was a flat, sorted `QListWidget` of section strings ("" for all); Collections showed a "None yet" paragraph; the sidebar was the entity splitter's left pane with no way to collapse it; F3 was free. Session 27's rail, 30 px grid and filter bar were the baseline and are unchanged. In real name files a trailing colon does not mark a continent (country headings often carry one), so the tree recognises continents by name and reads the rest from the order of the headings.
- Stage 1, inspector: the text on disk shows only when it differs from the text in memory, in a struck-through `disk_chip` ("No line yet" for an added line); the `disk` label keeps its text for screen readers and the older tests. The file and line, and the raw line, moved to one footer (`inspector_source`) for the field with the focus (the first field until another has it), and into each field's tooltip and accessible description. Engine `count_pill` builds the pill from `length_gauge`, so there is no second rule: "17 / 28", or the count alone where a field has no guide, at the gauge's level. The Session 20 counter line now shows only near or past the guide. `IllustrativePreviewCard.update_from_names` follows the typed values: a league-table row (position, place colour, short name, points), the long name over a score pill (code 2 - 1 OPP) and a ticker line, always against a made-up side; `ElidedLabel` keeps the table and ticker rows to one line. Fixed a latent card bug: after an unfold, the content kept the height it opened at as a cap, so names that came later were clipped. On a test file the inspector needs 482 px, down from 792, and fits without scrolling at 1280×800, 1100×700 and 1280×640, and at 125% and 150%.
- Stage 2, File sections tree: engine `section_heading` (now shared with the parser), `is_continent_heading` (`CONTINENT_HEADINGS`), `section_outline` (a continent heading groups the headings after it in the same file, until the next continent heading, a heading already under a continent earlier in that file, or an empty heading directly above another heading; the first continent found wins), `section_tree` (continents first, then the other sections, each with its count; an "X (heading only)" row for names directly under a continent heading, and "No file section", so nothing is dropped), `section_scope` and `in_section_scope`; `entity_shown` takes a set. Keys: "" is every section, a continent's name its whole group, `SECTION_OWN` and a name exactly one section (no real section starts with "#"). `SectionTree` keeps the keys, right-aligned counts, accessible text for each row, the folds while the window runs, and the search box over the tree. Saved searches store the key as before, so no file format changed. The outline takes about 4 ms and the tree under 1 ms on both FM27 files.
- Stage 3, sidebar: `sidebar_act` (F3) is a window action, not on the View menu, so the View menu, the command palette and every other key are unchanged; `sidebar_btn` beside the search box carries it ("Hide the sidebar ... (F3)" or "Show ...", accessible name "Sidebar"), and Keyboard shortcuts lists F3. `set_sidebar_shown` keeps every choice, gives the grid the room, gives the sidebar its width back when the splitter had squeezed it, and is kept as `view["sidebar"]`, as F4's `inspector` is.
- Stage 4, Collections: `collection_empty_btn`, New collection from selection, replaces the paragraph and calls `new_collection(True)`; it is off without a selection, and its tooltip and accessible description say why. A damaged collections file still shows its warning.
- Stage 5, tests: new `Session28Engine` (7), `Session28Inspector` (6), `Session28Preview` (4), `Session28Sections` (6), `Session28Sidebar` (5), `Session28Collections` (2) and `Session28Display` (1, at 125% and 150%); against the 3.12 code all 31 fail (25 errors, 6 failures). Old assertions were updated only where the brief replaced a widget: `Session7Window` and `Session8Window` (`section_list` to `section_tree`, and "None yet" to the button), `_Session20Window.choose_section`, `Session18Preview` (two tests) and the `Session20Gauges` cut test, for the new preview labels.
- Stage 6: CHANGELOG (Unreleased), the user guide (a new section, File sections and the sidebar, and new wording for the inspector and the length guides), the public roadmap's Next, this entry, and Session 23 moved to the archive.
- Targeted runs, offscreen, one process at a time, all passing: `Session28*` (31) in 8.8 s; Session 28 with `WindowSmoke`, `Session2Window`, `Session6Window`, `Session7Window`, `Session8Engine`, `Session8Window`, `Session8Scaling`, `Session9Settings`, `Session9Window`, `Session14Visual`, `Session14Display`, `Session15BatchRename`, `Session18Preview`, `Session19Engine`, `Session19IdColumn`, `Session19AddName`, `Session20Engine`, `Session20Search`, `Session20Gauges`, `Session20Cadence`, `Session21Fill`, `Session21Health`, `Session21Snapshots`, `Session22RollbackConfirm`, `Session27View`, `Session27Grid` and `Session27Filters` (180) in 51.7 s; `Session7Speed`, `Session20Speed` and `Session21Speed` (3) in 7.5 s. Full suite not run (Eve runs it).

### Release 3.13 - Eve, 26 November 2026

- **Published and verified:** GitHub Latest is `v3.13`, tagged release commit `1b66add`. Windows executable: 49,141,261 bytes, FileVersion/ProductVersion 3.13. Fresh download matches SHA-256 `3f1c8e73986fb79dbc891538cd71fb0f769e5ea7680b943d174a55c9f2674286`. GitHub main excludes both local instruction files.

- Mark authorised pushing, tagging, building and publishing release 3.13.
- Version, launcher and release documents synchronised to 3.13. Full suite already passed: 462 tests in 104.439 seconds, none skipped; the version/About check is repeated after the bump.
- Release includes the local-only instruction-file change. Existing historical copies remain in older commits and tags.
- README screenshots are explicitly labelled as showing an earlier interface. No executable launch or desktop visual check.

### Eve review - 26 November 2026

- Full offscreen suite: 462 tests passed in 104.439 seconds, none skipped. Log kept locally in `notes/full_suite_3.13.log`. No executable or desktop visual check performed.
- At Mark's request, `AGENTS.md` and `CLAUDE.md` stay on this PC but are removed from tracking and ignored. Session prompts now explain that they require those local files. Published history and tags retain their old copies.
- Version remains 3.12; release 3.13 is reviewed and awaits Mark's release approval. Nothing pushed, tagged, built or published.

### In progress

- Nothing.

### Next steps

- Eve: review, run the full suite once, and prepare release 3.13 with Mark's approval. The README's text and screenshots still show the 3.12 inspector and the flat File sections list (left alone, as the brief asked).

### Known issues / blockers

- None found. Two limits, by design: the tree reads the order of the headings, not geography, so a heading that is not a country but follows a continent's countries sits under that continent until one of the stop rules applies (every section stays selectable either way); and F3 is not on the View menu or in the command palette, which the brief kept unchanged, though it is on the sidebar button and in Keyboard shortcuts.

### Files touched

- `fm_name_editor.py`, `tests/test_engine.py`, `CHANGELOG.md`, `docs/ROADMAP.md`, `docs/SESSION_HANDOFF.md`, `docs/SESSION_HANDOFF_ARCHIVE.md`

---

## 25 November 2026 (Europe/London) — Claude Code (Session 27)

- **Tool:** claude (Claude Code)
- **Model:** Claude Opus 5.5 (`claude-opus-5-5`)
- **Brief:** Eve's Session 27 brief for release 3.12, a calmer grid and less chrome (private `notes/session_3.12_brief.md`, building on note 10 section 2). Mark's fixed choices: 30 px rows, and the view switcher in a left-hand icon rail.
- **Branch / commit:** main, this local commit `feat: a slimmer view rail, a calmer grid and one filter bar`; not pushed, not tagged

### Done this session

- Stage 0, checked first: a `QTabWidget` held the three pages under the toolbar (`CHANGES_TAB = 2`; `refresh_status` wrote "Changes (N)"; the remembered view kept `tabs.currentIndex()`). The entity page had a row of family buttons, then the search, Saved searches and the status buttons in one row. All three grids had 24 px rows with gridlines.
- Stage 1: `ViewStack`, a `QStackedWidget` that keeps `addTab`, `tabText` and `currentIndex`, with a 44 px rail of three checkable icon buttons down the left edge. The icons are single-colour SVG string constants (`VIEW_ICONS`), drawn with `QSvgRenderer` in the theme's colours; no image files, no new package. Each button triggers its view's action and carries a tooltip with its keys and an accessible name; the Changes button shows the count under its icon (hidden at nought), and `tabText` still reads "Changes (N)". `CHANGES_TAB` stays 2. Keys, the View menu, the palette and the remembered view are unchanged.
- Stage 2: `calm_grid` gives the entity, All lines and Changes grids 30 px rows (`GRID_ROW_HEIGHT`), stripes, no grid, and a 1 px rule under each row (`QTableView#grid::item`, with an explicit `:selected` rule so the selection colours stay). `PillDelegate` paints statuses (a tinted pill per word in its `STATE_COLOUR_NAMES` colour, muted for a change left out) and codes. `CadenceDelegate` inherits it and paints a muted italic dash (`EMPTY_CELL_MARK`) in an empty short-name or code cell, with "No short-name override" or "No code override" as its tooltip. The model is untouched. Columns are widened for pills (`widen_for_pills`); the review dialog's table is left as it was.
- Stage 3: engine `status_shown` (the status test, now shared with `entity_shown`) and `filter_counts`. `FilterBar` holds the family buttons and the status filters, each with its count, and stacks the two groups when the window is too narrow (as with Segoe UI at 150%). `refresh_filter_counts` runs from `refresh_status`: one pass over the entities, 26 ms on both FM27 files. The search row works as before.
- Stage 4: CHANGELOG (Unreleased), the user guide sentences that named the tabs and the filters beside the search box, the public roadmap's 3.12 bullet, this entry, and the oldest live entry moved to the archive.
- Tests: new `Session27View` (5), `Session27Grid` (4), `Session27Filters` (6), all passing. Targeted runs, offscreen, all passing: `Session27*` with `Session20Engine` and `Session8Engine` (23); `WindowSmoke`, `Session2Window`, `Session6Window`, `Session7Window`, `Session8Window`, `Session9Window`, `Session14Visual`, `Session14Display`, `Session15BatchRename`, `Session19AddName`, `Session20Search`, `Session20Cadence`, `Session21Health` (95); `Session20Speed` and `Session7Speed` (2) at their limits, slowest keystroke 0.111 s, slowest Session 7 step 0.823 s (save). Full suite not run (Eve runs it).

### In progress

- Nothing.

### Next steps

- Eve: review, run the full suite once, and prepare release 3.12 with Mark's approval. README still says "Changes tab" in a few places, and its screenshots (`docs/images/main-window.png`, `changes-tab.png`) show the old tab bar.

### Known issues / blockers

- None found. A few status-bar messages and tooltips still say "tab" (for example "Select rows on the Entities tab first."); the brief limited wording changes to the user guide.

### Files touched

- `fm_name_editor.py`, `tests/test_engine.py`, `CHANGELOG.md`, `docs/ROADMAP.md`, `docs/SESSION_HANDOFF.md`, `docs/SESSION_HANDOFF_ARCHIVE.md`

---

### Eve — release 3.12

- Session 27 commit reviewed. All 431 tests passed offscreen on Windows in 68.629 seconds, none skipped. Mark confirmed the interface was working well.
- Version synchronised across the source, launcher and release documents for the annotated source tag.

## 25 November 2026 (Europe/London) — Claude Code (Session 26)

- **Tool:** claude (Claude Code)
- **Model:** Claude Sonnet 5.5 (`claude-sonnet-5-5`)
- **Brief:** Mark's Session 26 brief for release 3.11.1 (snapshot roll-back fix), pasted at kick-off: targeted tests only, two local commits, no tag, build or push.
- **Branch / commit:** main, local `48116e9` `fix: clear stale restore flags after a snapshot roll back`, then `chore: release 3.11.1`; not pushed, not tagged

### Done this session

- Stage 0: the bug still held. `roll_back_to` put a snapshot's `restore_pending`, `restored_from` and `whole_excluded` back through `_put_doc`, so a roll back to a snapshot taken while a restore was pending, made after that restore was saved, left a clean file flagged as a pending restore.
- Stage 1: at the end of each document's pass in `roll_back_to`, a document that is clean has its three restore flags cleared, as `Operation._settle` does for Undo and Redo. A document left genuinely pending keeps them. No new UI or keys.
- Tests: new `Session26Engine` (5): roll back after the restore was saved (failed first), roll back to a pending restore, Undo of a roll back (failed first), a roll back across a Save, and a roll back to identical lines.
- Stage 2: CHANGELOG, this entry, and the oldest live entry moved to the archive. There is no `USER_GUIDE`; the README's snapshot wording is still right.
- Stage 3 (release prep, approved by Mark): 3.11.1 in `VERSION`, the module header and underline, a "Release 3.11.1" paragraph, the launcher banner (CRLF kept), README (badge, headers, "New in 3.11.1", history row), CHANGELOG (header, `## 3.11.1`, empty Unreleased) and the public roadmap. No download link or SHA-256.

### In progress

- Nothing.

### Next steps

- Eve: run the full suite once, tag `v3.11.1`, build, and ask Mark before pushing. When publishing: set the README and CHANGELOG status to released, drop "(ready for release; not yet published)", add the download bullet and SHA-256, and set the Tests badge (411 at 3.11; this session adds 5).

### Known issues / blockers

- None found.

### Files touched

- `fix` commit: `fm_name_editor.py`, `tests/test_engine.py`
- `chore` commit: `fm_name_editor.py`, `FM Name Editor.bat`, `README.md`, `CHANGELOG.md`, `docs/ROADMAP.md`, `docs/SESSION_HANDOFF.md`, `docs/SESSION_HANDOFF_ARCHIVE.md`

### Eve — release 3.11.1

- Reviewed `48116e9` and `a9980a5`: the fix is the one condition at the end of each document's pass in `roll_back_to`, cleared only when the document is clean; the five `Session26Engine` tests cover the stale case, a genuine pending restore, Undo, a roll back across a Save and identical lines. Conventional Commits, licence and copyright headers intact, no private files tracked, no playthrough details. Version 3.11.1 agrees in the module header, `VERSION`, the launcher banner, the README, the CHANGELOG and the public roadmap.
- Ran the full suite once, offscreen on this PC: 416 tests in 78 s, all passing, none skipped (the game's name files are here, so the live-file tests ran).
- Set both statuses to released, dropped "ready for release" from "New in 3.11.1", added a "What 3.11.1 adds" block with the download bullet and SHA-256, and set the Tests badge to 416. Public roadmap: 3.11.1 now, 3.11 done.
- Built the Windows executable from this tree without launching it: 49,061,343 bytes, version resources 3.11.1, SHA-256 `e441accb3dba14bd69776a6460b46a258531e48426f9f48df82438f9b05e65db`. Tagged `v3.11.1`.
- Mark approved the push and publication. `main` (3 commits) and the tag `v3.11.1` went to origin; the release was published as Latest with the exe attached, and a fresh download checked: 49,061,343 bytes, digest matching the local hash. The browser's passkey prompt could not work in OpenBot's browser, so the release went out through `gh` after Mark re-signed in.

---
