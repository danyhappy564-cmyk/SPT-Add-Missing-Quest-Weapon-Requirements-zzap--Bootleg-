<p align="center">
  <a href="README.md"><img alt="한국어" src="https://img.shields.io/badge/%ED%95%9C%EA%B5%AD%EC%96%B4-%ED%95%9C%EA%B5%AD%EC%96%B4%EB%A1%9C%20%EB%B3%B4%EA%B8%B0-6e7681?style=for-the-badge"></a>
  <a href="README.en.md"><img alt="English (this page)" src="https://img.shields.io/badge/English-This%20page-1f6feb?style=for-the-badge"></a>
</p>

### ⚠️ IMPORTANT NOTICE / DISCLAIMER

- **Original Author:** theGuiltyMan (Alptug Albayrak) and contributors
- **Original Repository:** SPT-Add-Missing-Quest-Weapon-Requirements
- **Original Link:** https://github.com/theGuiltyMan/SPT-Add-Missing-Quest-Weapon-Requirements
- **License:** MIT
- **This Port By:** R_F (danyhappy564-cmyk) — unofficial, AI-assisted port. Not affiliated with or endorsed by the original author.

1. **Reflection & Take-Downs:** I deeply reflect on the ECOT incident. As an AI-assisted "vibe coder," I will immediately delete files if the original authors ask.
2. **No Re-Distribution:** These ported builds are unverified, temporary fixes. Please do NOT re-upload or share them anywhere else.
3. **Do Not Pester Original Authors:** Never report bugs or pester original modders regarding issues from my unofficial ports.
4. **Full Credit & Respect:** I will always credit original creators on GitHub and prioritize their decisions above all else.
5. **Support Original Creators:** Instead of using my ports, please visit the original authors' Forge pages to leave kind words or tips.

---

## Changelog

The full changelog (1 entry) is in the [`changelog/`](changelog/) folder, 10 per file (higher number = newer, latest: [`CHANGELOG-001.md`](changelog/CHANGELOG-001.md)). Per-release summaries: [Releases](../../releases).

# AddMissingQuestRequirements

> Server-side SPT 4.1 mod that auto-expands quest weapon requirements to include modded clones.

![.NET 10](https://img.shields.io/badge/.NET-10.0-512BD4?logo=dotnet) ![SPT 4.1.5](https://img.shields.io/badge/SPT-4.1.5-8B0000) ![License: MIT](https://img.shields.io/badge/license-MIT-green)

A server-side SPT mod that automatically includes **modded weapons and attachments** in base-game quest conditions.

Every vanilla quest that says *"kill 10 PMCs with an AK-74"* implicitly means "any modded AK-74 clone too" — but the game only counts the specific weapon IDs BSG listed. This mod fixes that at server startup: it figures out what category each weapon and attachment belongs to, then expands quest conditions to include every same-category item installed on your server.

**No in-raid cost.** Everything happens once, when the server boots. Nothing is patched on the fly.

---

## About the SPT 4.1 port

This repository ports **guiltyman**'s original 4.0.13 mod to **SPT 4.1.5**. Its behavior is unchanged.

The mod isolates its SPT dependencies in `AddMissingQuestRequirements/Spt/`, so the remaining 7,000-line
pipeline was left completely untouched. Changes:

| | 4.0.13 | 4.1.5 |
| --- | --- | --- |
| Target | `net9.0` | `net10.0` |
| Packages | `SPTarkov.*` | `SPTushonka.*` |
| Metadata | Inherits `AbstractModMetadata` | Implements `IModMetadata` (+`HasPrepatcher`, −`IsBundleMod`) |
| Entry point | `IOnLoad.OnLoad()` | `IOnLoad.OnLoadAsync(CancellationToken)` |
| DB access | `DatabaseServer.GetTables().Templates` | Direct injection of `TemplateTable` |
| Locales | `Core.Services` | `Services.Locales` |
| `ModHelper` | `Core.Helpers` | `Helpers.Server` |
| `ISptLogger` | `Core.Models.Utils` | `SPTarkov.Common.Models.Logging` |
| Logger colors | SPT's own `LogTextColor` / `LogBackgroundColor` / `LogLevel` | `Spectre.Console.Color` / `Microsoft.Extensions.Logging.LogLevel` |

**One change affected tests**: in 4.0, `ModHelper.GetAbsolutePathToModFolder` was virtual, so
tests could subclass `ModHelper` to create a fake. It became non-virtual in 4.1, preventing that
approach. Adding a `Func<Assembly, string>` constructor to `SptModDirectoryProvider`
resolved this (the existing `ModHelper` constructor remains and delegates to it). This is a smaller testing seam than adding an interface.

**Load order was moved later**: `TraderRegistration + 9999` (309,999) → `PostLoad + 50000` (1,050,000).

This mod changes weapon-condition arrays **in place** on quest objects already in the DB. If another mod
writes quests afterward, those changes silently disappear—especially if it **replaces whole quest objects**:
the expanded arrays belong to discarded objects, so the expansion is lost **entirely**.

This is an actual case. [SptQuestLive](https://github.com/Viper-9/SptQeustLive)
does the following at `PostLoad + 1`:

```csharp
quests[questId] = quest;   // JSON 에서 새로 만든 객체로 통째 교체
```

At the old priority, this mod ran **690,000 priority units earlier**, so every quest overwritten by SptQuestLive
lost its expansion. Neither mod logged anything about it.

Running later has no cost. Quest conditions are served on demand, so there is no deadline. Unlike **adding items**
(which SPT's `DatabaseIntegrityService` forces into `Preload`), editing existing quests has no cutoff.
Later execution actually better serves this mod's purpose, since more modded weapons and quests
will have been loaded by then.

**Verification**: the original test suite plus 6 load-order regression tests = **all 570 pass**.
In-game testing has not yet been done.

---

## Install

1. Build or download the release. Drop the whole folder into `SPT/user/mods/`:

    ```
    SPT/user/mods/AddMissingQuestRequirements/
        AddMissingQuestRequirements.dll
        config/
            config.jsonc
        MissingQuestWeapons/
            QuestOverrides.jsonc
            WeaponOverrides.jsonc
            AttachmentOverrides.jsonc
    ```

2. Start the SPT server. You should see one line in the server console:

    > `AddMissingQuestRequirements ready in 1047ms — 20 of 49 weapon-quests changed (50 of 918 conditions). Weapons: 203 items across 66 types. Attachments: 1990 items across 1338 types.`

3. Launch the game. Quest kill counts should now tick on modded weapons of the same type.

**Nothing to configure to use the mod** — defaults cover all vanilla quests. Read on only if you want to customize behaviour or add support for your own mods.

---

## Build from source

Requirements: .NET 9 SDK. Clone, then:

```bash
dotnet build -c Release
```

The mod DLL lands in `AddMissingQuestRequirements/bin/Release/AddMissingQuestRequirements/`. Copy the built folder into `SPT/user/mods/AddMissingQuestRequirements/` alongside `config/` and `MissingQuestWeapons/`.

**Auto-deploy is on by default.** `SptRoot` defaults to `E:\SPT 4.1`, so a Release build drops the DLL + config tree straight into `{SptRoot}\SPT\user\mods\AddMissingQuestRequirements\`.

If your install is elsewhere, either pass it per build:

```bash
dotnet build -c Release -p:SptRoot="D:\your\SPT"
```

or set it once by copying `local.props.template` → `local.props` (git-ignored) and filling in `SptRoot`.

Binaries are refreshed every build; `config/config.jsonc` and the three `MissingQuestWeapons/*.jsonc` files are only written when they are not already there, so your edits survive rebuilds. To build without deploying, pass `-p:DeployToSpt=false`, or set `SptRoot` to `CHANGE_ME`.

Only the mod itself deploys. `SptDbExporter/` is a developer tool — it dumps the item/quest/locale database to disk so the Inspector and the integration tests have an offline slice — and is opt-in:

```bash
dotnet build SptDbExporter/SptDbExporter.csproj -c Release -p:DeployExporter=true
```

Run the test suite:

```bash
dotnet test --filter "FullyQualifiedName!~Integration"        # unit tests only (fast, fully hermetic)
dotnet test --filter "Category=Integration"                   # integration tests (need an SPT DB slice)
```

Integration tests look for an SPT database slice in this order: the `SPT_TEMPLATES_DIR` + `SPT_LOCALE_EN_PATH` env vars, then a local `SptDbExporter/export/` directory walked upward from the test binary. When neither is present the integration tests short-circuit to a no-op (still pass, but assert nothing). Produce a slice by running `SptDbExporter` against a real SPT install, or point the env vars at your `SPT_Data/database/` tree.

---

## How it works (at a glance)

At server startup, the mod runs three phases:

1. **Discover overrides.** Every mod's `MissingQuestWeapons/` folder is scanned and the override files are merged.
2. **Categorize items.** Each weapon in the game DB is assigned one or more type names (`AssaultRifle`, `Shotgun`, `BoltActionSniperRifle`, …) via a rule chain; attachments are categorized the same way (`Silencer`, `Suppressor`, `Collimator`, …).
3. **Patch quests.** For every quest condition, if it lists a specific weapon ID the mod expands it to include every weapon of the same type. Attachment groups are treated similarly.

Once the server finishes startup, the in-memory quest data has been rewritten. From that point on, the game behaves as usual — no runtime hooks.

---

## Configuration

All user-editable settings live in three JSONC files. Comments and trailing commas are allowed.

### `config/config.jsonc` — global settings

| Field | Type | Default | What it does |
|---|---|---|---|
| `enabled` | bool | `true` | Master switch. Set to `false` to skip the entire pipeline on next server start. The startup line confirms it's disabled; no quest or item data is touched. |
| `parentTypes` | object | see file | Makes one type "kind of" another. A weapon tagged `Revolver` is also implicitly `Pistol`. |
| `excludedItems` | string[] | `[]` | Item IDs to ignore completely during categorization. |
| `excludedWeaponTypes` | string[] | `[]` | Type names whose weapons are excluded from expansion. |
| `weaponLikeAncestors` | string[] | `["Weapon","Knife","ThrowWeap","Launcher"]` | Which DB-root nodes count as "weapons" for categorization. `Launcher` covers underbarrel grenade launchers (GP-34, M203, GP-25), which live outside the `Weapon` subtree. |
| `includeParentCategories` | bool | `true` | When a weapon belongs to a specific type like `BoltActionSniperRifle`, should it also count as the broader parent type `SniperRifle`? |
| `bestCandidateExpansion` | bool | `false` | If a quest lists 5 weapons where 4 share a type and 1 doesn't, expand using the shared type anyway (with a warning). |
| `unknownWeaponHandling` | int | `2` | What to do with IDs the mod can't find: `0`=Strip, `1`=KeepInDb, `2`=KeepAll. |
| `validateOverrideIds` | bool | `false` | Warn at startup for any override IDs not in the DB. |
| `debug` | bool | `false` | Emit detailed logs **and** write a JSON + HTML debug report to the mod folder. |

### `MissingQuestWeapons/QuestOverrides.jsonc` — tweak individual quests

Top-level structure:

```jsonc
{
  "version": 2,
  "overrideBehaviour": 0,          // how THIS file merges with other mods' copies
  "excludedQuests": [
    "5c1234c286f77406fa13baeb",    // these quests are left untouched
    ...
  ],
  "overrides": [
    {
      "id": "59ca2eb686f77445a80ed049",   // quest ID
      "expansionMode": 2,                  // see table below
      "conditions": [],                    // which sub-conditions this applies to (empty = all)
      "includedWeapons": ["SVD"],          // forcibly include these (IDs or type names)
      "excludedWeapons": [],               // forcibly exclude these (IDs or type names)

      // Optional mod-group fields (for weaponModsInclusive / weaponModsExclusive):
      "modsExpansionMode": 0,
      "includedMods": [],
      "excludedMods": []
    },
    ...
  ]
}
```

**`expansionMode` (for the weapon list)**

| Value | Name | Meaning |
|---|---|---|
| `0` | `Auto` | Default. Full pipeline — type expansion → whitelist additions → aliases → blacklist removals. |
| `1` | `WhitelistOnly` | Discard the game's weapon list; use `includedWeapons` only. Good when BSG's list is wrong. |
| `2` | `NoExpansion` | Keep the game's weapon list; don't add same-type weapons. `includedWeapons` still applies. |

**`modsExpansionMode` (for `weaponModsInclusive` / `weaponModsExclusive`)**

| Value | Name | Meaning |
|---|---|---|
| `0` | `Auto` | Singleton groups with ≥2 same-type peers expand; multi-item AND-bundles (like "Test Drive" suppressor+scope combos) stay verbatim. |
| `1` | `WhitelistOnly` | Discard the original field, rebuild from `includedMods` only. |
| `2` | `NoExpansion` | Keep the original groups verbatim; `includedMods` still appended. |

**`includedMods` / `excludedMods`**

Bare attachment IDs add/remove single items. Type names (like `"Suppressor"`) expand to every attachment of that type. Exclusion rules: a bare ID drops any group containing it; a type name drops only groups whose members are *all* in that type.

### `MissingQuestWeapons/WeaponOverrides.jsonc` — weapon categorization

| Field | What it does |
|---|---|
| `manualTypeOverrides` | Force a specific weapon ID into one or more types. Useful when the rule chain misses a niche weapon. Format: `"itemId": "Type1,Type2"`. |
| `canBeUsedAs` | Declare that two weapon IDs are interchangeable for quest purposes (e.g. a modded AK variant counts as the base AK). Format: `"id_a": ["id_b"]`. |
| `aliasNameStripWords` | Words stripped from weapon locale names before the auto-aliasing pass. Use for pure-cosmetic suffixes like `"(FDE)"`. Never put model/mechanism words here. |
| `aliasNameExcludeWeapons` | Weapons that should *not* participate in short-name aliasing. |
| `customTypeRules` | Your own type-detection rules. See "Writing type rules" below. |

### `MissingQuestWeapons/AttachmentOverrides.jsonc` — attachment categorization

Same fields as WeaponOverrides but for attachments:

| Field | What it does |
|---|---|
| `manualAttachmentTypeOverrides` | Force an attachment ID into types. |
| `canBeUsedAs` | Cross-link interchangeable attachment IDs. |
| `aliasNameStripWords` | Strip color/finish suffixes before auto-aliasing. |
| `customTypeRules` | Your own attachment type rules. |

---

## Writing type rules

Rules classify items by looking at their properties. The mod ships with built-in rules; you add your own under `customTypeRules` in the respective overrides file.

A rule has four parts:

```jsonc
{
  "conditions": { /* what the item must satisfy — all keys ANDed */ },
  "type": "TypeName",                       // the name to assign
  "alsoAs": ["OtherType", ...],             // optional extra types
  "applyToManualOverrides": false           // optional, see "Stacking on manual overrides" below
}
```

### Available conditions

| Key | Checks |
|---|---|
| `hasAncestor` | `"AssaultRifle"` — item's `_parent` chain contains a node with this `_name`. |
| `properties` | `{ "BoltAction": true, "ammoCaliber": "Caliber556x45NATO" }` — all listed `_props` values match. |
| `caliber` | `"Caliber762x39"` — shorthand for `_props.ammoCaliber` equality. |
| `nameContains` | `"pump"` — case-insensitive substring check against the locale name. |
| `nameMatches` | `"^HK\\s*416"` — regex against locale name. |
| `descriptionMatches` | Regex against locale description. |
| `pathMatches` | Regex against the full `_parent`-chain name path (most powerful, most brittle). |
| `and` / `or` / `not` | Meta-conditions. `and` / `or` take an array of objects; `not` takes one object. |

### Examples

**Tag every bolt-action sniper explicitly:**

```jsonc
{
  "conditions": {
    "hasAncestor": "SniperRifle",
    "properties": { "BoltAction": true }
  },
  "type": "BoltActionSniperRifle"
}
```

**Keyword-based custom category: "russian AK-family assault rifles":**

```jsonc
{
  "conditions": {
    "and": [
      { "hasAncestor": "AssaultRifle" },
      { "or": [
          { "nameMatches": "^AK[-\\s]?\\d" },
          { "nameContains": "Kalashnikov" }
      ]}
    ]
  },
  "type": "russian_ar"
}
```

**Attachment functional type by `muzzleModType`** (built-in examples from the shipped rules):

```jsonc
{ "conditions": { "hasAncestor": "Muzzle", "properties": { "muzzleModType": "silencer" } },   "type": "Suppressor"  },
{ "conditions": { "hasAncestor": "Muzzle", "properties": { "muzzleModType": "brake"    } },   "type": "MuzzleBrake" },
// "conpensator" is BSG's spelling in the item database — not a typo in this config.
{ "conditions": { "hasAncestor": "Muzzle", "properties": { "muzzleModType": "conpensator"  }}, "type": "Compensator" }
```

### Stacking on manual overrides

Non-core rule conditions (`nameContains` / `nameMatches` / `pathMatches` / `descriptionMatches`) are skipped for any item that is already listed in `manualTypeOverrides`. The assumption is that you wrote the override because the heuristic was wrong, so re-applying it would undo your intent.

When the opposite is true — you want a grouping rule like an "HK family" name-match to stack on top of structural overrides like `"AssaultRifle,AssaultCarbine"` — set `"applyToManualOverrides": true` on that single rule:

```jsonc
{
  "conditions": {
    "or": [
      { "nameMatches": "^HK" },
      { "descriptionMatches": "( HK |Heckler|Koch)" }
    ]
  },
  "type": "HK",
  "applyToManualOverrides": true
}
```

Core rules (`hasAncestor` / `properties` / `caliber`) always stack regardless of this flag.

### The `{directChildOf:X}` template

Use this as a `type` value instead of a literal name. At runtime it resolves to the `_name` of whichever node sits directly below `X` in the item's chain. The built-in weapon rule is a single one-liner:

```jsonc
{ "conditions": { "hasAncestor": "Weapon" }, "type": "{directChildOf:Weapon}" }
```

This automatically assigns every weapon to its immediate SPT category (`Pistol` / `AssaultRifle` / `Shotgun` / …) without listing them.

---

## Debugging

Turn on `"debug": true` in `config/config.jsonc`. On the next server start you'll get:

- **Detailed log output** — every category assignment, every quest patch, every skipped ID.
- **`AddMissingQuestRequirements-debug-report.json`** next to the DLL. Structured dump of: settings, every weapon and attachment with its assigned types, every patched quest with `before` / `after` for each condition.
- **`AddMissingQuestRequirements-debug-report.html`** — same data as an interactive browseable report. Open it in a browser. The Quests tab is the most useful view: a search box filters by quest name/ID, and a "hide noop" toggle focuses on conditions the mod actually changed. Expand a quest to see each condition's before/after weapon list and mod groups side by side.

The HTML report is the **same format** the standalone Inspector tool produces (see `./inspect.bat`), so you can compare against the "what should happen" baseline without SPT running.

### Logging

The SPT console always receives Info / Success / Warning lines (Overrides
loaded, Weapons categorized, Attachments categorized, the startup summary,
and any warnings). The file `AddMissingQuestRequirements.log` next to the
DLL receives everything, including Debug lines when `debug: true` in
`config/config.jsonc`. The file is truncated on every server start, so you
always get a single clean transcript per run.

If you are debugging behaviour, turn on `debug` and read the log file —
the console stays readable and the detailed trace lives on disk.

If you hit an issue, open the HTML report, find the problem quest, and look at what got added or missing. Most misbehaviours are either:

- **Wrong type assigned** → add a `manualTypeOverrides` entry for the specific weapon/attachment, or write a `customTypeRules` rule.
- **Over-expansion** (too many weapons added to a quest) → add a `QuestOverrides` entry with `expansionMode: 2` (`NoExpansion`) or use `excludedWeapons`.
- **Under-expansion** (a modded weapon not getting picked up) → check if it's in the right type; use `canBeUsedAs` or `includedWeapons`.

---

## Advanced topics

### Override merging across mods

Every installed mod can ship its own `MissingQuestWeapons/` folder. The mod scans all of them and merges the contents. Conflicts are resolved by `overrideBehaviour`:

| Value | Name | Meaning |
|---|---|---|
| `0` | `IGNORE` | Default. Entries later in the merge don't overwrite earlier ones. |
| `1` | `MERGE` | Arrays are unioned. |
| `2` | `REPLACE` | Later entry wins completely. |
| `3` | `DELETE` | Later entry removes earlier. |

Each file has a top-level `overrideBehaviour` (the default for its entries) that individual entries can override:

```jsonc
{
  "id": "59ca2eb686f77445a80ed049",
  "behaviour": 2,                // this entry fully replaces any prior mod's override
  "includedWeapons": ["MyCustomWeaponId"]
}
```

Individual array values can also carry a behaviour:

```jsonc
"includedWeapons": [
  "AK",
  { "value": "ObsoleteWeaponId", "behaviour": 3 }   // DELETE
]
```

### Intra-group AND, cross-group OR

This matters only if you're tweaking `weaponModsInclusive` / `weaponModsExclusive` on a condition.

- A single group of `[A, B]` means the weapon must carry **both** A and B (AND).
- Multiple groups `[[A], [B]]` means the weapon must carry either A or B (OR).

The mod preserves AND-bundles verbatim when expanding. If you need to widen a bundle, you have to express the new alternative as a **new group**, not by adding items to the existing one.

### Multi-mod layering example

Suppose mod A ships `AttachmentOverrides.jsonc` with a `canBeUsedAs` entry for its custom scope. Mod B wants to override that link. Mod B's file:

```jsonc
{
  "version": 2,
  "overrideBehaviour": 1,     // default: MERGE
  "canBeUsedAs": {
    "mod_b_custom_scope": ["mod_a_custom_scope"]
  }
}
```

Since neither declares `REPLACE`, the resulting map unions both entries. Mod A's link stays; Mod B's link is added.

### File versioning

Every config file has a top-level `"version"` integer. When you upgrade the mod and a newer version ships, old files are auto-migrated on load — your settings survive. You'll see a warning in the log if anything couldn't be migrated cleanly.

---

## Getting help

Turn on `"debug": true` and restart the server once, then open an issue with:

1. Your `config.jsonc`, `WeaponOverrides.jsonc`, `QuestOverrides.jsonc`, `AttachmentOverrides.jsonc`.
2. `AddMissingQuestRequirements-debug-report.json` and `AddMissingQuestRequirements-debug-report.html` from next to the DLL.
3. `AddMissingQuestRequirements.log` from next to the DLL.
4. A description of the quest / weapon / attachment that's misbehaving.
