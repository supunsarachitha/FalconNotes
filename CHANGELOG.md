# Changelog

All notable changes to Falcon Notes are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- Test-only dependency updates: xUnit v3 4.0.2 → 4.0.4, bUnit 2.14.0 → 2.15.2. Version 1.7.2 (build 12).
- Dependency updates: Markdig 1.4.0 → 1.6.0; Microsoft.Data.Sqlite.Core, Microsoft.AspNetCore.Components.Web,
  Microsoft.Extensions.Logging.Abstractions and Microsoft.Extensions.Logging.Debug 10.0.12 → 10.0.14; bUnit (tests only)
  2.11.3 → 2.14.0. Version 1.7.1 (build 11).

### Fixed

- A note's files keep the order they were added in when several are added at the same moment (a restore, or a
  multi-file upload on a fast device). Before, files that got the same time could come back in random order.

### Added

- Phase 0 skeleton, Android first: the solution (`FalconNotes.Core`, `FalconNotes.UI`, `FalconNotes.App`, and their
  test projects), central package versions, and an Android app (`lk.stechbuzz.falconnotes`) that shows a page from the
  Razor class library in a `BlazorWebView`. It has no permissions and Android Auto Backup off.
- Tailwind CSS 4.3.3 build step: the pinned standalone CLI is downloaded once and checked against its published
  SHA-256, and the stylesheet is the web app's `index.css` with Falcon Notes additions at the end.
- `Button` and `Spinner`, ported from the web app with their classes, and their component tests.
- The encrypted database: SQLite3 Multiple Ciphers with AEGIS-256 pinned, a raw 256-bit key, and the app's pragmas.
  A wrong key is reported as `DatabaseKeyException`.
- Start-up check: the device key is created on first run and kept in Android's secure storage; a database whose key is
  missing or wrong shows a Key lost screen and is never touched.
- Attachment encryption ported from the Maple Notes server (the MNAE chunked AES-256-GCM format) and a media handler
  that serves decrypted attachments to the page with HTTP ranges, so large videos play and seek.
- The system file picker, a fast "save as" on Android, and opening files in the system's apps.
- CI on GitHub Actions: Core and UI tests on Linux, Windows and macOS, and an Android release build that fails if the
  app asks for a network permission.
- Core, everything but the screens: the text rules (titles, todo lists, habits and their streaks and charts, dates,
  relative times, Markdown editing, tag suggestions, the tag tree and menu order) with the web app's tests; keys
  derived from the device key; the database schema and migrations, with a copy kept before each upgrade; notes with
  every rule of the web app (lists, search, filters, pin, archive, trash and its 30-day purge, daily notes, moves,
  labels, delete all, storage use); labels, preferences and the profile; attachments added to the encrypted store;
  Markdown rendering; hourly maintenance. Search over 50,000 notes takes about 0.14 s.
- Backups in the Maple Notes web app's format: export to a ZIP of Markdown, plain text or JSON in any folder layout,
  with files, saved where you choose (`falcon-notes-{date}.zip`); restore from this app's, the web app's or a server's
  exports, or single Markdown, text and JSON files. Restoring the same backup twice changes nothing.
- The falcon mark, drawn and approved by the owner, with the Android adaptive icon and splash made from it.
- The app shell: a sidebar at 1,024 px and wider, a drawer below it, the search box, the side menu in the user's
  chosen order and size, the labels list and a month calendar, and the profile footer. `Icon`, `Logo`, `Toaster`,
  `ConfirmDialog` and `DropdownMenu`, ported with the web app's markup and classes. The theme, accent and native
  chrome (Android first) are applied before the first paint.
- Welcome (start writing, or restore from a backup) and Key lost (move the unreadable data aside and start again,
  with or without a restore), wired into start-up: no profile yet always opens Welcome, with the app shell held back
  from both screens.
- Notes: Home (today's note, pinned notes and the feed), the composer (titles with today's date suggestion, the
  format toolbar and its shortcuts, tag suggestions, attaching files through the native picker with progress),
  note cards (the actions menu, double-tap to edit, checkbox ticks saved in the background, labels), the attachment
  gallery and image viewer (Open and Save a copy), and the `?tag`, `?q`, `?day` and `?label` filters, Archive, Quick
  notes and Trash. "Shrink photos" and paste/drag-and-drop for attachments are not yet wired up (the native file
  picker covers every platform meanwhile); Share on Android is left for the platform pass.
- The clipboard, for a note's "Copy text".
- The Todo tab: a form to start a new list, `TodoCard` (tick, add, edit and remove items; edit them all at once as
  Markdown; rename, label, pin, archive or delete the list) and `ItemsEditor`, ported with the web app's markup,
  shortcuts and tests.
- The Habits tab: a form to start a new habit, `HabitRow` (tick a day, rename, archive or delete), `ArchivedHabitRow`,
  `HabitChart` (the share of days done per week or month, with streaks for one habit) and `HabitCalendar` (a month at
  a glance), with the week header and the collapsed Archived habits section, ported with the web app's markup and
  tests.
- The Tags page: every tag with how many notes use it, nested under their parents, a filter and the A–Z/Most used
  orders (`TagBranch`, `Core/Text/TagTree.cs`). Settings → Labels (`LabelSettings`, `LabelRow`, `LabelColorPicker`):
  turning labels on or off, and creating, renaming, recolouring and deleting the account's labels. The side-menu
  calendar and labels list, and the `?label=` filter on Home, were already wired in from earlier phases.
- The Settings page shell (`Settings.razor`), with every section: Profile (display name, storage use, Erase all
  data), Appearance, Side menu (order by arrows, text size — pointer drag is left for a later pass), Writing and
  Editing, Features (without Link previews; "Shrink photos before adding"), Labels, Backup & data (`ExportService`
  and `RestoreReader`/`RestoreRunner` are now wired into the app, which Welcome's restore flow already depended on
  but had never been registered), and Privacy & security.
- The app lock (docs/03): a PIN (PBKDF2-HMAC-SHA256, 210,000 iterations, a growing lockout after five wrong tries),
  the Lock screen (shown before the router itself mounts, so nothing can navigate around it), the sidebar's Lock
  button, the background timer (Android `Window.Stopped`/`Resumed`), and `FLAG_SECURE` while the lock is on, which
  also blanks the app from the recent-apps thumbnail. Biometric unlock is stubbed off for now: AndroidX
  `BiometricPrompt` is not yet an approved dependency (docs/02), the same open question as `SkiaSharp` for photo
  shrinking.
- Erase all data (Settings → Profile): deletes the database, attachments, database copies and cache, and forgets the
  device key, then returns to Welcome.
- Help: the adapted user guide (`UI/Help/Guide.cs`, docs/08), with a contents list and every section.
- Share on Android: the image viewer's Share button hands a decrypted copy of the image to the system share sheet
  (`IShare`, `AndroidShare`), the same `cache/open/` mechanism Open already uses.
- `scripts/check-licenses.py`, ported from the Maple Notes server, checks every NuGet package the app ships or
  builds with against the licence policy and regenerates `THIRD-PARTY-NOTICES.md` from the exact dependency
  versions; it also added the Lucide icon licence that file had been missing. `WindowSoftInputMode = AdjustResize`
  on `MainActivity`, so the composer and dialogs stay above the keyboard.
- Android release signing: a Release build is signed with the keystore named in the git-ignored
  `src/FalconNotes.App/signing.local.props`, and `dotnet publish` makes a signed AAB for Google Play and a signed
  APK for direct installs.
- A website for GitHub Pages (`site/`, published by the Website workflow from `main`), with a privacy policy page at
  `privacy.html`, and screenshots of the app in `docs/screenshots/`.
- Fingerprint or face unlock for the app lock on Android (AndroidX `BiometricPrompt`, through the newly approved
  `Xamarin.AndroidX.Biometric`). Turn on **Unlock with fingerprint or face** in Settings → Privacy & security, shown
  when the device has a fingerprint or face enrolled (one added in the device's settings shows as soon as you come
  back to the app); the prompt then opens by itself on the Lock screen, and stands in for the PIN where Settings
  asks for it. The PIN always works too. Help describes it again.
- **Shrink photos before adding** (Settings → Features, off by default) now works on Android. Large photos are
  resized to at most 2560 pixels on their longest side and saved as JPEG, often a tenth of the size, upright and
  without their location and camera details. A photo is kept as it is when it has transparent parts, when the device
  cannot decode it, or when shrinking would save less than a tenth; so are GIFs and animated WebP and AVIF images.
  It uses Android's own image codecs, so the app gains no library. The switch was already in Settings but did nothing.
  Help describes it again.
- **Labels in backups.** Every export format now lists each note's labels by name, and the manifest lists the colours
  of the labels in use (manifest version 3, the format Maple Notes has written since 1.9.0). Restoring a backup, from
  this app or from Maple Notes, brings each note's labels back: a label is matched by name to one already here, or
  created in the colour it had. One that cannot be created, for example past the limit of 100, is reported and the
  notes arrive without it. The summary adds "Added {n} labels." Older versions of either app restore these backups as
  before, without the labels.
- **Photo size** (Settings → Features, with Shrink photos before adding on): choose how far photos shrink. **Large**
  (2560 pixels on the longest side, JPEG quality 85%) is the size photos were shrunk to before, and stays the default;
  **Medium** (1920 pixels, 80%) and **Small** (1280 pixels, 75%) save much more space.
- **Daily-note template:** with daily notes on, any note can be chosen from its ⋯ menu as the template, and each new
  day's note starts with its text (without its title). Settings → Features shows which note it is and can stop using
  it.
- **Help in the menu** (Settings → Features, on by default): turn it off to hide Help from the side menu. The guide is
  then opened from a Help link at the foot of Settings.
- **Backgrounds** (Settings → Appearance). Choose a festive pattern to sit behind your notes: Halloween, Christmas,
  New Year, Valentine's Day, Easter, Diwali, Vesak, Eid or Lunar New Year, each drawn for Falcon Notes in a light and
  a dark version. Your notes, the accent colour and the icons stay as they are, and **None** or **Remove background**
  takes the pattern away. Help describes it.
- **Automatic backups** (Settings → Backup & data, off by default). Turn on **Back up automatically** and choose a
  folder, and Falcon Notes saves a backup of everything there every day, week or month: all your notes, archived
  ones too, with their files, as the same ZIP an export makes. It keeps the newest 3, 5 or 10 and deletes the older
  ones; no other file in the folder is ever touched. It checks when it opens and every hour while it is open, since
  it cannot run while closed. **Back up now** makes one at once. If a backup fails, for example because the folder
  was deleted, Settings and Home say so until one works. These backups are not encrypted, so choose a folder only
  you can open. Android only for now; it needs no new permission. Help describes it.
- **Hide a label's notes** (Maple Notes 1.16.0): in Settings → Labels, the eye next to a label keeps notes and quick
  notes with that label out of Home and the Quick notes tab. They show on the label's page, where a line says they
  are hidden, and in searches, and todo lists keep their tab. Taking the label off a note, or turning the eye off,
  brings the note back, and nothing is hidden while labels are turned off. The side menu marks such labels. The
  database gains a column for it (schema version 2), and a copy is kept before the upgrade. Backups do not carry the
  setting, so a restored label does not hide its notes.

- Locked notes (docs/04, docs/07; this app's own, the web app has none), **off by default**: turn on **Note lock**
  in Settings → Privacy & security. Then **Lock** in the ⋯ menu of a note, quick note or todo list hides it: the card
  shows a lock in its top right corner, when it was written, and none of its title, text, files or labels. A locked
  note stays in its lists and on its label's page, and is left out of searches, its tags' lists, tag counts and
  suggestions; its files are not opened; it cannot be the daily-note template. **Unlock…** asks for the PIN, or a
  fingerprint or face where the app lock allows it, and opens the note to be read and changed; **it locks again by
  itself** when you go to another page, leave the app or close it, and **Lock now** does so at once. A note being
  edited stays open until the edit is saved or cancelled. **Remove lock**, on an open note, takes the lock off for
  good. The PIN is the app lock's: the first lock asks for one and leaves the app lock off, and while a note is
  locked the PIN is asked for, not chosen again, when the app lock is turned on, and can be changed with the lock
  off. Pinning, archiving and deleting a locked note need no PIN. Exports and automatic backups hold locked notes as
  plain text, so **Export ZIP…** and choosing the automatic backups' folder ask for the PIN while a note is locked;
  the backup format is unchanged, and a restored note is not locked. Turning Note lock off only takes **Lock** out
  of the menus: notes already locked stay locked and can still be unlocked. Schema migration 3 adds
  `Notes.IsLocked`. Help has a new section, **Locked notes**.
- **Export to PDF** (docs/04, docs/07; this app's own, the web app has none), **off by default**: turn on **Export
  to PDF** in Settings → Features. **Export to PDF…** in the ⋯ menu of a note, quick note or todo list then saves
  that note as a PDF where you choose on the device, under its first line as the file's name. The PDF has the note's
  text as the screen formats it (headings, lists, ticked and open boxes, quotes, code, tables, links with their
  addresses written out), when it was written, and its pictures; files that cannot be on a page, such as a video,
  are named at the end. It is A4, black on white whatever your theme, with real text in any script the device
  shows, which can be selected and searched (Sinhala, Tamil and Arabic look right, but do not copy out exactly), and
  numbered pages when there are several. A locked note can be exported only
  while it is unlocked to be read. A PDF is not encrypted, and it is not a backup: it cannot be restored. Android
  only for now; it uses Android's own PDF drawing, so the app gains no library and needs no new permission. Help
  describes it.
- **Keep line breaks** (docs/04, Markdown rendering; this app's own, the web app has none), **off by default**:
  lines typed one under another in a note are joined into one paragraph, as Markdown does and Maple Notes shows
  them. Turn on **Keep line breaks** in Settings → Writing to have every line shown on its own line, as you typed
  it, on the screen and in a note's PDF. Only how notes are shown changes: no note is rewritten, backups are the
  same, and turning it off puts every note back as it was. Help says so under **New lines**.
- **Mood tracker** (docs/04, Moods; this app's own, Maple Notes has none yet), **off by default**: turn on **Mood
  tracker** in Settings → Features, and a smiley button sits beside the paperclip where you write a note or quick
  note, the Today card too. It opens five smilies, from awful to great; the one you choose is saved with the note
  and shows after its time. To change it, edit the note and choose another; choose the same one again to take it
  off. Changing only the mood does not mark a note as edited, a locked note hides its mood, and todo lists and
  habits have none. Turning the switch off hides the smilies and keeps every mood. **Backups keep it**: each
  format writes one more line for a note that has a mood (`mood: great`), and restoring brings it back; a note
  without one is exported exactly as before, and Maple Notes and earlier versions of Falcon Notes restore such a
  backup as before, without the moods. The database gains a column for it (schema version 4), and a copy is kept
  before the upgrade. Help describes it.
- **Stickers** (docs/04, Stickers; this app's own, Maple Notes has none), **off by default**: turn on **Stickers** in
  Settings → Features, and add sticker packs under it with **Add pack…**. A pack is a ZIP file of PNG, JPEG, GIF or
  WebP pictures, with an optional `sticker-pack.json` for its name, author, licence and order; the app still never
  goes online, so packs are downloaded in the browser or made by hand. Adding a pack with the same ID updates it, and
  **Remove** deletes one. A sticker button then sits beside the paperclip (and the smiley) where you write a note or
  quick note; choose as many stickers as you like, and they show small, in a row above the note's other files. Each
  sticker is copied into the note as one of its encrypted files, so removing its pack leaves the notes as they are,
  and turning the switch off hides only the button. A note's PDF draws them an inch across. **Backups keep them**:
  each sticker is an ordinary picture among the note's files, plus one more list saying which files are stickers
  (`stickers:`, `Sticker:`, `"stickers"`), written only for a note that has one; Maple Notes and earlier versions of
  Falcon Notes restore them as ordinary pictures. Packs are not in backups. The database gains a column for it
  (schema version 5). Help describes it.
- A rule and its test, at the owner's request: an update never loses notes (CLAUDE.md, docs/11). `UpgradeKeepsNotesTests`
  takes a database with one of everything back to the schema of each earlier version, starts it as an update does,
  and compares every row and file with what was there; a migration added without its undo fails a test.

### Changed

- The falcon mark (`fixtures/falcon-mark.png`, docs/06) replaced with a new feather design, as a transparent PNG
  rather than a hand-drawn SVG: the Android adaptive icon, splash screen and in-app `Logo` (now an `<img>`, not
  inline paths) are all generated from it.
- The app ID is `lk.stechbuzz.falconnotes` (it was `dev.falconnotes.app`), changed before the first release.
- Android release builds shrink their Java code with R8, which Google Play asks for; the download is smaller.
- Help describes what version 1.0.0 does: it no longer mentions fingerprint or face unlock, shrinking photos,
  pasting or dragging files into a note, or dragging the side menu's items, which are not built yet, and it now
  mentions the picture viewer's share button.
- The README describes the app as built, with screenshots, instead of the plan.
- The README and the website link to the Maple Notes website and its live demo, and say what Maple Notes adds. They no longer say the web app's backups have no labels: since Maple Notes 1.9.0 they do, and Falcon Notes
  leaves them out on restore.
- The Android app now asks for the `USE_BIOMETRIC` and `USE_FINGERPRINT` permissions, for fingerprint or face unlock.
  They are granted at install with no prompt. It still has no internet permission. The README, the website and the
  privacy policy said the app asks for no permissions, and now name this one.
- Falcon Notes now follows Maple Notes 1.15.0 (it followed 1.8.0), apart from what needs a server; Settings and Help
  say "Based on Maple Notes 1.15.0". Help describes the daily-note template, the photo sizes and Help in the menu.
- Falcon Notes now follows Maple Notes 1.16.0 (it followed 1.15.0); Settings says "Based on Maple Notes 1.16.0".
- Opening **Labels…** from a note's ⋯ menu no longer puts the cursor in the find-or-create field, so the keyboard
  stays down until you tap the field.
- A note shows only its own attached files as images; any other image in its Markdown shows its description.
- The database's write-ahead log is cut back after each checkpoint.
- Settings → Labels, Settings → Backup & data and Help no longer say that labels are not part of exports.
- The README, the website and the privacy policy say that a backup holds each note's labels.
- A note file over 4 MB inside a backup is refused before it is read, and a manifest over 64 MB is treated as
  unreadable, as in Maple Notes since 1.11.
- The Lock screen shows no message when a fingerprint or face prompt closes without unlocking. It used to be written
  to show "That didn't work. Please try again." under the PIN field.
- The README links to Buy me a coffee, at the top and in a new Support section, as the Maple Notes README does.
- The README, the website and the privacy policy describe automatic backups, and the README and the website the
  backgrounds.
- The README is reorganised: a contents list, a section on how Falcon Notes relates to Maple Notes, and the limits
  as a list. It no longer describes how the repository was set up or points to the prompts used to build it.

- Where Settings asks for the PIN (turning the app lock off, changing the PIN, erasing), the dialog now says "Too many
  tries. Try again in {n} seconds." while the wait after five wrong PINs runs; it used to say "That PIN is not
  right." even for the right one. The line for a daily-note template that cannot be used names a locked note too.
- Android builds of an update are checked on the emulator with `scripts/update-check/`, which compares what every
  page shows before and after the new version is installed over the old one.

### Removed

- `reference/maple-notes-1.8.0/scripts/`, the web app's licence check, which this project ported to `scripts/`.
- `reference/maple-notes-1.8.0/src/` and `tests/`, the copy of the web app's 1.8.0 source. The app follows Maple Notes
  1.15.0 now, and the place to port from is its repository on GitHub. The licensing policy the project follows is
  kept as `docs/licensing.md`; the 1.8.0 documents and screenshots stay in `reference/`.
- `KICKOFF-PROMPT.md`, the prompts used to start each phase of the build, and the Android project template's
  `AboutResources.txt` in the storage benchmark. Neither was used by anything.
- The generated stylesheet `src/FalconNotes.UI/wwwroot/css/app.css` is no longer in the repository. It was already
  git-ignored and is built by Tailwind on every build.

### Fixed

- The side menu no longer slides under the status bar and the navigation bar after the app is left with Back and
  opened again (found on a Pixel 8 Pro; docs/12, Edge to edge). Android makes the screen anew then, and the new
  page was never told how much room the system bars take; on an older WebView the top bar went under as well. The
  same slip could leave the status bar's icons the wrong shade for the theme, and stop Forgot PIN's erase from
  finishing, after such a restart. Version 1.5.0 has the fault too.
- Android: the last row of the side menu, with your name and the **Lock now** button, no longer lies under the
  system's navigation bar. With three-button navigation it was hidden and could not be tapped; with gesture
  navigation it was clipped. The sidebar on tablets is fixed the same way.
- A file whose name holds invisible text-reordering characters, which can make `invoice…exe` read as a PDF, is added
  under its name without them.
- A link written as `//host/…` in a note opens as another site, not as a page of the app.
- Android 14 and earlier: the app draws behind the status and navigation bars, as it does on Android 15 and later.
  Before, it showed a purple status bar and a black navigation bar there.
- The picture viewer's buttons no longer sit under the status bar on Android.
- Closing the Labels dialog (Cancel, Save, Esc or a tap outside) no longer leaves an empty box on the note.
- The actions menu (the three dots) on notes, todo lists and trashed notes is shown when opened. Before, it opened
  inside the card, out of place and hidden.
- Key lost: the screen is shown when the device key is missing. Before, the app opened to a blank page, because the
  service behind its two buttons was not registered in the app.
- Welcome → Restore from a backup… now shows what the chosen file holds. Before, the button kept spinning after
  the file was chosen and the restore could not be started from there.
- Forgot your PIN → Erase and start over now goes to Welcome. Before, the Lock screen stayed until the app was
  restarted. Erase all data in Settings also turns the app lock's screenshot blocking off at once.
- Android: starting the app a second time returns to the open window. Before, it could stack a second window that
  did not respond, which with the app lock on left a Lock screen that took no PIN.
- Turning note titles on or off now updates the notes already on screen. Before, a note could show its title twice,
  or lose it, until the app was restarted.
- Settings → Appearance: choosing a theme or an accent colour, and the device switching between light and dark,
  now change the app at once. Before, the appearance was set only once, before the saved settings had loaded.
- `Placeholders.razor` kept `@page` routes for Todo, Habits and Tags after Phase 5 ported real pages for them, which
  made Blazor's router throw "ambiguous routes" on start-up and left the WebView blank.
- The Core and UI tests no longer fail at random, which had failed CI on Linux and Windows. Tests running side by
  side emptied each other's database connection pools; they now run one at a time (docs/11). And four tests listed a
  note's files in the order of IDs made within one millisecond, which is random; the files now get distinct times.
- Three component tests no longer fail at random: the tag filter's test on Home and the calendar's count test looked
  at the page from the test's thread while it was loading, which can leave bUnit with the elements of an earlier
  render, and a locked-notes test reached for a menu before it had opened.
- Three UI tests no longer fail at random on a busy machine: the new biometric unlock tests, the Tags page's sort
  test and the todo card's menu test checked the page before a click had been handled. They now wait for it. (CI
  failed once in the UI tests on the Mac; with the processors busy these failed locally in about 1 run in 10.)
