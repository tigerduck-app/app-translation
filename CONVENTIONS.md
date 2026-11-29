# Translation Source Conventions

This file is the contract for how `source/<locale>.json` is structured and how
keys are named. Read this before adding or renaming keys.

## Source layout

Each `source/<locale>.json` has exactly four top-level groups:

```json
{
  "shared":  { "<key>": "<value>", ... },
  "android": { "<key>": "<value>", ... },
  "apple":   { "<key>": "<value>", ... },
  "backend": { "<key>": "<value>", ... }
}
```

Generation rule:

- Android bundle gets `shared ∪ android`
- Apple bundle gets `shared ∪ apple`
- Backend bundle gets `shared ∪ backend`

A key may appear in only one group at a time. Keys are **alphabetically sorted**
within each group; the rebucket / generator scripts depend on this for stable
diffs.

The canonical locale (`en`) defines the authoritative key inventory per group.
Every other source locale must match the canonical key set in each group; if a
translation isn't ready yet on a working branch, copy the English value as a
placeholder. A pull request can't merge with one: see *Checks before merging*.

## Choosing a group

Default to `shared`. Only put a key under `android` or `apple` when the **string
references a platform-specific OS primitive** that the other platform doesn't
have. Examples:

- `android`: notification channel names/descriptions, exact-alarm permission,
  battery-optimization permission, "press back again to exit" toast
- `apple`: Live Activity copy, Info.plist purpose strings, and other
  Apple-only OS primitives (Siri shortcut prompts, App Clip invocation
  strings, …)

An Info.plist purpose string (the text in a system permission prompt) is an
`apple` key that is also listed in `APPLE_INFO_PLIST_KEYS` in
`tools/localization/generate_localizations.py`, mapped to its Info.plist key.
The generator writes those into each `<locale>.lproj/InfoPlist.strings`,
which is the only place iOS reads them from. Name them `permission_*`, e.g.
`permission_photo_library_add_usage` → `NSPhotoLibraryAddUsageDescription`.
A Home Screen quick action's title is listed there too, mapped to itself: the
app's Info.plist sets `UIApplicationShortcutItemTitle` to the key, and iOS looks
the title up as a key in InfoPlist.strings (`library_virtual_pass_title`). Such
a key can stay in `shared` when the Android app shows the same text.
- `backend`: strings only the tigerduck-backend server renders — push
  notification copy it composes itself, in the recipient device's language.
  These never reach an app bundle. Do **not** put a string here merely
  because the server sends it: if an app also displays that wording, it
  belongs in `shared`, which flows into the backend bundle too.

UI labels that *exist on both platforms but happen to be wired up first on one*
go in `shared`, not in the platform group. "I haven't translated this on iOS
yet" is not a reason to put a key under `android`.

## Forking a shared key per platform

If a previously-shared string needs different wording on each platform, **move
it out of `shared`** and add it to both `android` and `apple` with the
respective values. This keeps the divergence explicit and reviewable in a
single diff. Don't leave the original in `shared` and shadow it from a platform
group — keys must be unique across groups within a locale.

### OS-branded feature names (intentional forks)

Some strings differ between platforms **on purpose** because Apple and Android
brand the same OS feature differently. The string is the same concept, but the
feature has a different official name on each OS, so the copy must match what
the user sees in their system UI.

The canonical example is the live class/assignment notification surface:

- **Apple** calls it **"Live Activity"** (Lock Screen / Dynamic Island).
- **Android** calls it **"Live Updates"**.

So every key that names this feature is forked across `apple` and `android`
with the platform's own term — this is correct and must **not** be "deduplicated"
back into `shared`:

| Key | `apple` | `android` |
|---|---|---|
| `live_activity_settings_enable` | "Enable live activity" | "Enable Live Updates" |
| `live_activity_settings_description` | "Live activity shows…" | "Live Updates shows…" |
| `live_activity_settings_reset_confirm_title` | "Reset all live activity settings?" | "Reset all Live Updates settings?" |
| `live_activity_settings_sound_hint` | "…the \"Live activity\" notification channel…" | "…the \"Live Updates\" notification channel…" |
| `notification_setup_description` | "…and live activity arrive…" | "…and Live Updates arrive…" |
| `permission_notifications_description` | "…notifications and live activity will not appear." | "…notifications and Live Updates will not appear." |
| `permission_warning_description` | "…notifications and live activity may not display…" | "…notifications and Live Updates may not display…" |

#### Exception: these two brand names are not translated

`Live Activity` and `Live Updates` are the one exception to the rule below.
In every locale **except Chinese** they stay in English, exactly as spelled
here -- do not follow Apple's or Google's localized naming for them, and do
not transliterate them.

| Locale group | `apple` term | `android` term |
|---|---|---|
| `zh-Hant`, `yue-HK` | 即時動態 | 即時更新 |
| `zh-Hans` | 实时活动 | 实时更新 |
| every other locale | Live Activity | Live Updates |

Chinese keeps a translated name: the product's own Chinese names, chosen in
the v2.1.0 spec (§4.7). They are deliberately not always the OS vendor's
label -- Pixel Settings calls the Android feature 最新即時資訊 (zh-TW) and
实时动态 (zh-CN), which this repo used until then, and the spec replaced
them with 即時更新 / 实时更新. Do not revert them to the Pixel labels.
Everywhere else the English names are used verbatim, by the same decision --
including where the vendor localizes them (Pixel's ja ライブ情報 and ko
실시간 업데이트 were in use here from bfa83913 until v2.1.0).

Chinese copy must **not** carry the English in parentheses or apposition.
`即時動態 (Live Activity)` and `即時動態 Live Activity` are both wrong; the
name alone is right.

Write the surrounding sentence so the English name works as an
indeclinable foreign noun -- no case endings, no article that has to agree
with a gender it does not have, and singular agreement on any verb that
takes it as a subject. This is the same treatment `TigerSync` gets under
*TigerDuck's own product names* below.

For OS-branded primitives other than the two above, keep the **brand term**
consistent with how that OS localizes the feature in the target language
(follow Apple's / Google's own localized naming), and keep the surrounding
sentence parallel between the two platforms so they don't drift apart in
meaning.

Apply the same rule to any future OS-branded primitive (e.g. Apple "Focus" vs
Android "Do Not Disturb", "Shortcuts" vs "Routines"): fork the key, match each
platform's term, keep the rest of the sentence aligned.

### TigerDuck's own product names (never translated)

The opposite case: names TigerDuck coins for its own features are **proper
nouns**, so they stay in Latin script in **every** locale, exactly as spelled
here. They are never translated, never case-folded, and never described with a
generic phrase in one locale and a name in another.

| Name | What it covers |
|---|---|
| **TigerSync** | Everything the account syncs through the TigerDuck backend: timetable, assignment state, colours, custom names, settings. Key prefixes `cloud_sync_*`, `settings_sync_*`, `sync_*`, `onboarding_sync_*`. |
| **TigerDuck Web** | The read-only web app a student signs in to with the phone app; key prefix `web_login_*`. |

Write the surrounding sentence so the name works as an indeclinable foreign
noun -- subject or object, never inflected, and never carrying an article that
has to agree with a gender it does not have. Chinese and Japanese take a space
on each side (`啟用 TigerSync`); Korean binds its particles directly
(`TigerSync는`, not `TigerSync 는`) but still spaces a following noun
(`TigerSync 설정`).

This rule exists because the feature previously had no declared status. Across
55 locales it had accumulated four English spellings (`Cloud Sync`,
`cloud sync`, `Cross-device sync`, `cross-device sync`) and roughly fifty
translations, and 45 locales disagreed with themselves between
`cloud_sync_title` and `onboarding_sync_title` -- the same screen calling the
same feature two different things. A coined name has one spelling by
construction.

**When adding a name here:** rename in `source/*.json` for all 51 locales in
one commit, then regenerate. Do **not** rename the JSON keys to match -- they
are internal, and `cloudSyncEnabled` in both apps is a persisted preference
key whose rename would silently drop every existing user's setting.

## Campus building names (Chinese and English only)

The empty-classroom finder names the main campus's buildings with
`empty_classroom_building_<code>` keys, where `<code>` is the building's code
in lower case (`empty_classroom_building_tr` for TR). A building has two names
and no more: the Chinese name the school gives it and the English name on the
school's English pages. Signs, maps and timetables use one of the two, so a
third name, translated or transliterated, would match nothing a student can
find on campus. These keys therefore follow the pattern of the two brand
names above:

| Locale group | Value |
|---|---|
| `zh-Hant`, `yue-HK` | the Chinese name, in Traditional characters (研揚大樓) |
| `zh-Hans` | the same name in Simplified characters (研扬大楼) |
| every other locale | the English name, exactly as `en` has it (AAEON Building) |

The English values in the other locales are final, not placeholders waiting
for a translation: do not translate them, and do not transliterate the Chinese
name. Take both names from the school's own publications: the Chinese from
the campus layout map (校內配置圖), and the English from its English pages,
such as the Office of International Affairs' table of building codes. Write
館 in Traditional Chinese, never 舘, and 馆 in Simplified. A building with no
official English name takes its code and the word Building as its English
name, as `IA Building` for 醫揚大樓, and Chinese keeps its Chinese name. The
app shows the name the room booking site gives a building that has no key.

## Department names (Chinese and English only)

The member pages name a student's department, graduate institute or program from the department
code in the student ID, with `course_member_department_<code>` keys, where `<code>` is its course
code in lower case (`course_member_department_cs` for CS, 資訊工程系). Each has a `_short` twin for
the members list, where the English drops a leading "Department of" or "Graduate Institute of"; a
program or honors program keeps its full name in `_short`. Like a building, a department has two
names and no more: the Chinese name and the English name that the Office of Academic Affairs'
course department code table (課程系所代碼表) gives it.

| Locale group | Value |
|---|---|
| `zh-Hant`, `yue-HK` | the Chinese name (資訊工程系), the same in both keys |
| `zh-Hans` | the same name in Simplified characters (资讯工程系) |
| every other locale | the English name, exactly as `en` has it (Department of Computer Science and Information Engineering; Computer Science and Information Engineering in `_short`) |

As with the building names, the English values in the other locales are final, not placeholders:
do not translate them. A department whose code is not confirmed gets no key; the app then shows no
department.

## Naming keys

Keys are `snake_case` and lead with a stable feature/area prefix so related
strings cluster together when sorted. Existing prefixes (use one of these
before inventing a new one):

| Prefix | Area |
|---|---|
| `action_` | Generic verbs (Add, Cancel, Done, Confirm, …) reused across screens |
| `add_course_` | Add-course flow |
| `app_` | App-level state (`app_name`, reset, exit) |
| `assignment_` | Assignment list, filters, status, time formatting |
| `browser_` | The Android app's in-app browser (TigerDuck browser): its bars, menu, sheets and sign-in screen; `android` group |
| `calendar_` | Calendar screen |
| `class_table_` | Class table screen |
| `color_picker_` | Color picker dialog |
| `coming_soon_` | "Coming soon" placeholder dialog |
| `common_` | Cross-feature small bits ("Not signed in" etc.) |
| `conflict_course_picker_` | Course-conflict picker dialog |
| `course_card_` / `course_*_value` | Course card / detail formatters |
| `course_member_` | Course members list and member page; `course_member_department_<code>` names a department (see *Department names*) |
| `desktop_` | Desktop-app surface (see *Surface prefixes* below) |
| `empty_classroom_` | Empty-classroom finder; `empty_classroom_building_<code>` names a building (see *Campus building names*) |
| `error_` | Generic error messages |
| `feature_` / `feature_category_` | Feature names + grouping in launcher / more screen |
| `greeting_` | Time-of-day greetings |
| `home_` | Home screen sections |
| `library_` | Library feature |
| `live_activity_` | Live activity status text + iOS-style live-activity feature |
| `live_activity_settings_` | Live-activity settings screen |
| `login_` / `onboarding_` | Onboarding + login screens |
| `more_section_` | "More" tab grouping |
| `notification_` | Notifications (channels are android-only; titles/descriptions are shared) |
| `permission_` | OS permission prompts and explanations |
| `refreshing_message` | Pull-to-refresh + similar |
| `score_` | Scores screen |
| `settings_` / `settings_section_` | Settings screen |
| `sync_` | Sync indicators |
| `tab_editor_` | Tab editor screen |
| `update_` | In-app update prompt + "what's new" |
| `watch_` | Watch-app surface (see *Surface prefixes* below) |
| `web_login_` | Signing in to TigerDuck Web from the phone: the QR scanner and the approve page |
| `weekday_*_caption` | Weekday in front of a time ("週二 08:10"); `weekday_*_short` is the column header form |
| `weekday_*_short` | Short weekday labels |
| `widget_` | Home-screen widgets |

Suffix conventions:

- `_title`, `_description`, `_message`, `_subtitle`, `_hint` — distinguish heading vs body text
- `_short` — abbreviated form
- `_caption` — a weekday in front of a time ("週二 08:10"), while `_short` is the column header form
- `_undo` — paired undo action
- `_confirm`, `_dismiss`, `_action` — for dialog buttons
- `_value` — for parameterized text used as a labeled field value
- `_with_<context>` — variant of a base key with extra context appended (e.g. `class_table_rename_with_course`)

Before adding a key, search the source for an existing one that fits. Avoid
near-duplicates like `error_network_unavailable` vs `network_error`.

### Surface prefixes (`desktop_`, `watch_`)

Most prefixes name a *feature area*. Two name an **app surface** (form factor)
instead: `desktop_` and `watch_`. A surface prefix marks a string that renders
only on that surface's own UI, where the layout or wording differs from the main
phone/tablet app. The main app is the default surface and carries **no** surface
prefix — `score_title` is the phone screen, `desktop_score_title` is the desktop
window, `watch_now_next_title` is the wrist.

Compose a surface prefix in front of the normal feature-area naming, then apply
the usual suffix conventions: `desktop_settings_section_interface`,
`watch_course_instructor_label`. Everything after the surface prefix follows the
same rules as an unprefixed key.

**Name the form factor, not the OS.** The prefix is `desktop_`, not `mac_`, even
though the desktop app ships on macOS first — a desktop string is the same string
whether the build target is macOS, Windows, Linux, or something else, so the key
must not bake today's OS into its name. A future Windows/Linux desktop build
reuses these keys untouched; `mac_` would have forced a rename. Same logic for
`watch_` (the watch surface) over `apple_watch_` / `watchos_`: watchOS today,
potentially Wear OS later.

For the same reason, **surface-prefixed keys live in `shared`, not in the
`android` / `apple` platform groups.** The `android` / `apple` split is about
which *OS primitive* a string touches (see *Choosing a group*); a surface is a
form factor that can be built on more than one OS, so its strings stay in
`shared` and flow to whichever platform bundle compiles that surface. Only fork a
surface key into a platform group if it genuinely references a platform OS
primitive, under the normal forking rule.

A string that is merely *about* a surface but renders on the main app is **not** a
surface-prefixed key. `onboarding_watchos_title` ("Apple Watch support") is phone
onboarding copy that happens to name the watch, so it stays under `onboarding_`
(and in `apple`, because it uses the "Apple Watch" brand term) — it does not get
the `watch_` prefix. Reserve `watch_` / `desktop_` for strings that actually draw
on that surface. Likewise, don't clone a base key into a surface prefix just
because the surface shows the same label — reuse the unprefixed `shared` key and
add a surface key only when that surface's copy genuinely diverges.

## Translation reference locales

When translating a new or revised key, refer to these source locales rather
than translating from scratch — they capture intent and tone choices that the
canonical English value alone may miss.

- **`zh-Hant`, `zh-Hans`, `yue-HK`** — translate by referring to **each
  other**. These three Chinese variants share vocabulary, grammar, and a lot
  of UX wording that doesn't map cleanly back through English. If only one of
  the three has a finished translation, start from that one and adapt;
  consult `en` for disambiguation, not as the primary source.
- **All other locales** — translate by referring to **`en`**. The English
  source is canonical (see `config/locales.json` → `canonicalLocale`) and is
  guaranteed to be complete and current.
- **Campus building names** are not translated in any locale; see *Campus
  building names* above.

If you're adding a key and only have a translation ready in one locale,
copy the canonical (`en`) value as a placeholder for every other locale per
the schema rule above, while the branch is in progress. The `untranslated`
check fails a pull request that still carries one, so translate every locale
for real, following the reference policy, before it merges.

Some values are right as English: a name, a unit, or a word the language
itself uses (German *Semester*, French *Total*, the *Cc* mail header).
`config/same-as-english.json` lists each of them with its reason and the
locales it's right in; see *Checks before merging*.

## Cross-platform development workflow

Strings are co-developed across the Android and Apple repos, both of which
include this folder as a git submodule.

When you're iterating on a feature that adds strings on **one platform only**,
just add the keys, regenerate, commit on `main`, and bump the submodule pin in
that platform's repo.

When you're iterating on a feature that adds strings on **both platforms at
the same time**:

1. Push a `feature/<name>` branch in `app-translation` with the new keys.
2. In each platform repo, point its submodule at `feature/<name>` for the
   duration of the feature work (so both apps see the same in-flight keys).
3. When the feature lands, fast-forward `feature/<name>` into `main` here,
   then bump both platform repos' submodule pins to the new `main` SHA.

This keeps `main` shippable on both platforms and avoids the situation where
one app's submodule pin references a SHA the other app hasn't picked up yet.

## Regenerating outputs

The tools need **Python 3.9 or newer**: 3.9 is macOS's own `python3`, and CI
tests 3.9 and the newest release. They use the standard library only.

```bash
python3 tools/localization/generate_localizations.py
```

The script validates the source schema (group structure, no cross-group key
collisions, identical key inventory across locales per group) before writing
anything. Outputs land in `generated/backend/...` and are checked in.

Android's and Apple's outputs are not checked in. The Android app's Gradle build
runs `generate_localizations.py --platform android --output-dir <build dir>` on
every build, and each Apple target's build runs it with `--platform apple`, from
the `source/` the submodule pin points at, so a pin bump is all it takes there.
`generated/android/` and `generated/apple/` are in `.gitignore`. `--platform`
picks the platforms a run writes (backend by default), and `--output-dir` writes
one platform's files into a directory of its own.

It also runs a **cross-locale contamination check**: if two unrelated locales
share 20 or more identical values that are not the canonical English, the run
fails. Matching key inventories only prove every locale has every string --
they say nothing about what language the string is in, which is how nine
locales once shipped 40-96 German values each. Locale pairs that legitimately
overlap (Chinese variants, `pt-BR`/`pt-PT`, Scandinavian, `cs`/`sk`, ...) are
listed in `_RELATED_LOCALE_PAIRS` in the script; add a pair there, with a
reason, if you hit a false positive.

## Checks before merging

Every pull request runs `.github/workflows/source-checks.yaml`, two checks of
`source/` (each on Python 3.9 and the newest) and the tools' own tests. Run
them before pushing:

```bash
python3 tools/localization/check_sources.py keys
python3 tools/localization/check_sources.py untranslated
python3 -m unittest discover -s tools/localization
```

**`keys`** fails unless every locale has exactly `en`'s keys in each of the
four groups: the same keys, not only as many, so a locale missing one key and
carrying a stray one fails too. It also fails on an empty value or one that
isn't a string, a key a file holds twice (JSON would keep the last one
silently), a key both in `shared` and a platform group, and a group other than
the four. It lists every problem in every locale at once.

**`untranslated`** fails on any value outside English (`en-GB` and any other
`en-*` aren't checked) that is still exactly `en`'s for the same group and key,
ignoring surrounding spaces. A value with nothing to translate isn't checked:
once its placeholders (`%1$s`, `%2$@`, `%1$lld`, ...), digits, punctuation and
symbols are left out, no letters remain (`%1$@ · %2$@`, `114-1`).

When the check names a value, translate it. When English is right for that
locale, add it to `config/same-as-english.json` instead. Each entry there has:

- `reason`: why English is right, required;
- `keys` and/or `prefixes`: `group.key` names, such as
  `shared.school_mail_cc` or the prefix `shared.empty_classroom_building_`,
  sorted;
- `locales`: the locales it's right in, sorted, or `"*"` for all of them; or
  `except` instead: every locale but these, sorted.

Most entries name their locales one by one. The check then also fails when a
listed locale's value has been translated since, so the entry can't quietly
let it go back to English: drop that locale from the entry. It also fails on
an entry without a reason, a key or prefix `en` doesn't have, and a locale
that doesn't exist.

The names this file keeps in English (*TigerDuck's own product names*,
*Live Activity* and *Live Updates*, *Campus building names*, *Department
names*) are entries too, with `"*"` or with the Chinese locales as `except`.
