<p align="center">
  <a href="README.md"><img alt="한국어 (현재 문서)" src="https://img.shields.io/badge/%ED%95%9C%EA%B5%AD%EC%96%B4-%ED%98%84%EC%9E%AC%20%EB%AC%B8%EC%84%9C-1f6feb?style=for-the-badge"></a>
  <a href="README.en.md"><img alt="English" src="https://img.shields.io/badge/English-Read%20in%20English-6e7681?style=for-the-badge"></a>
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

## 변경 이력

전체 변경 이력 1개는 [`changelog/`](changelog/) 폴더에 10개씩 나눠 있습니다 (번호가 클수록 최신, 최신 파일: [`CHANGELOG-001.md`](changelog/CHANGELOG-001.md)). 릴리즈별 요약은 [Releases](../../releases).

# AddMissingQuestRequirements

> Server-side SPT 4.1 mod that auto-expands quest weapon requirements to include modded clones.

![.NET 10](https://img.shields.io/badge/.NET-10.0-512BD4?logo=dotnet) ![SPT 4.1.5](https://img.shields.io/badge/SPT-4.1.5-8B0000) ![License: MIT](https://img.shields.io/badge/license-MIT-green)

A server-side SPT mod that automatically includes **modded weapons and attachments** in base-game quest conditions.

Every vanilla quest that says *"kill 10 PMCs with an AK-74"* implicitly means "any modded AK-74 clone too" — but the game only counts the specific weapon IDs BSG listed. This mod fixes that at server startup: it figures out what category each weapon and attachment belongs to, then expands quest conditions to include every same-category item installed on your server.

**No in-raid cost.** Everything happens once, when the server boots. Nothing is patched on the fly.

---

## SPT 4.1 포팅에 대해

원작 **guiltyman** 의 4.0.13 용 모드를 **SPT 4.1.5** 로 포팅한 저장소입니다. 동작은 그대로입니다.

이 모드는 SPT 의존성이 `AddMissingQuestRequirements/Spt/` 폴더에만 격리돼 있어서, 나머지 7,000줄
파이프라인은 한 줄도 안 건드렸습니다. 바뀐 것:

| | 4.0.13 | 4.1.5 |
| --- | --- | --- |
| 타깃 | `net9.0` | `net10.0` |
| 패키지 | `SPTarkov.*` | `SPTushonka.*` |
| 메타데이터 | `AbstractModMetadata` 상속 | `IModMetadata` 구현 (+`HasPrepatcher`, −`IsBundleMod`) |
| 진입점 | `IOnLoad.OnLoad()` | `IOnLoad.OnLoadAsync(CancellationToken)` |
| DB 접근 | `DatabaseServer.GetTables().Templates` | `TemplateTable` 직접 주입 |
| 로케일 | `Core.Services` | `Services.Locales` |
| `ModHelper` | `Core.Helpers` | `Helpers.Server` |
| `ISptLogger` | `Core.Models.Utils` | `SPTarkov.Common.Models.Logging` |
| 로거 색상 | SPT 자체 `LogTextColor` / `LogBackgroundColor` / `LogLevel` | `Spectre.Console.Color` / `Microsoft.Extensions.Logging.LogLevel` |

**테스트에 영향이 있던 것 하나** — 4.0에서 `ModHelper.GetAbsolutePathToModFolder` 는 virtual 이라
테스트가 `ModHelper` 를 상속해 가짜를 만들 수 있었습니다. 4.1에서 virtual 이 아니게 바뀌면서 그
방식이 막혔습니다. `SptModDirectoryProvider` 에 `Func<Assembly, string>` 생성자를 하나 추가해서
해결했습니다 (기존 `ModHelper` 생성자는 그대로 두고 위임). 인터페이스를 새로 만드는 것보다 작은 이음매입니다.

**로드 순서를 뒤로 옮겼습니다** — `TraderRegistration + 9999`(309,999) → `PostLoad + 50000`(1,050,000).

이 모드는 DB에 이미 있는 퀘스트 객체의 무기 조건 배열을 **제자리에서 고칩니다.** 그래서 이 모드
뒤에 퀘스트를 쓰는 모드가 있으면 작업이 조용히 날아갑니다 — 특히 퀘스트 **객체를 통째로 교체**하는
모드면 확장된 배열이 버려지는 객체에 들어있어서 **완전히** 날아갑니다.

가상의 이야기가 아닙니다. [SptQuestLive](https://github.com/Viper-9/SptQeustLive) 가
`PostLoad + 1` 에서 이렇게 합니다:

```csharp
quests[questId] = quest;   // JSON 에서 새로 만든 객체로 통째 교체
```

예전 우선순위로는 이 모드가 **69만 단위 먼저** 돌아서, SptQuestLive 가 덮어쓰는 퀘스트는 전부
확장을 잃었습니다. 양쪽 다 아무 로그도 안 남기고요.

늦게 도는 건 비용이 없습니다. 퀘스트 조건은 요청마다 서빙되니 마감이 없고, **아이템 추가**와 달리
(그건 SPT `DatabaseIntegrityService` 때문에 `Preload` 강제입니다) 기존 퀘스트 수정에는 컷오프가
없습니다. 오히려 늦을수록 이 모드 목적에 유리합니다 — 그때쯤이면 모드 무기도 모드 퀘스트도 더
많이 들어와 있으니까요.

**검증**: 원작 테스트 스위트 + 로드 순서 회귀 테스트 6개 = **570개 전부 통과**합니다.
인게임 테스트는 아직 안 했습니다.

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
