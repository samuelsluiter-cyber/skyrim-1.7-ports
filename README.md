# Skyrim SE/AE 1.7.104 – Unofficial SKSE Plugin Ports & Fixes

Open-source rebuilds and runtime fixes for popular Skyrim SE/AE SKSE plugins that fail on **Skyrim 1.7.104 (SKSE 2.3.x)** with *"must be recompiled for new address library"* or break due to the **1.7.99+ `PlayerInputHandler` / `MenuEventHandler` vtable layout changes**.

Every build below is:
- Compiled from open-source upstream code against **CommonLibSSE-NG 13.1.0** (`12d61f3`)
- Reproducibly cross-compiled on macOS/Linux with `clang-cl` + `lld-link` + `xwin` (no Windows/MSVC required)
- **Live-verified on Skyrim 1.7.104 / SKSE 2.3.1** (plugin loads cleanly, hooks & menus register without errors)
- Distributed as **DLL-only** (or DLL + INI) drops under each upstream project's original license with full credit and SHA-256 checksums

---

## Ported Plugins (Live-Verified on Skyrim 1.7.104)

| Mod | Upstream / Nexus | License | What Was Fixed for 1.7.104 | Download (Release) |
|---|---|---|---|---|
| **ENB Helper SE** | [aers/ENBHelperSE](https://github.com/aers/ENBHelperSE) · [Nexus 23174](https://www.nexusmods.com/skyrimspecialedition/mods/23174) | MIT | CommonLibSSE-NG 13.1 rebuild + `GetPlayerRuntimeData().currentLocation` (all 12 ENB C exports verified live) | [**v2.2.0-skyrim-1.7.104**](https://github.com/samuelsluiter-cyber/ENBHelperSE/releases/tag/v2.2.0-skyrim-1.7.104) |
| **Payload Interpreter** | [D7ry/PayloadInterpreter](https://github.com/D7ry/PayloadInterpreter) · [Nexus 65089](https://www.nexusmods.com/skyrimspecialedition/mods/65089) | MIT | CommonLibSSE-NG 13.1 rebuild + `ModActorValue` & `__cdecl` updates (fixes 1.7.x load error) | [**v1.0.0-skyrim-1.7.104**](https://github.com/samuelsluiter-cyber/PayloadInterpreter/releases/tag/v1.0.0-skyrim-1.7.104) |
| **TK Dodge RE - Script Free** | [max-su-2019/TK_Dodge_RE](https://github.com/max-su-2019/TK_Dodge_RE) · [Nexus 56956](https://www.nexusmods.com/skyrimspecialedition/mods/56956) | MIT | CommonLibSSE-NG 13.1 + **1.7.99+ `SprintHandler::ProcessButton` vtable shift fix** (`0x04` → `0x06`) + runtime-safe accessors | [**v0.4.9-skyrim-1.7.104**](https://github.com/samuelsluiter-cyber/TK_Dodge_RE/releases/tag/v0.4.9-skyrim-1.7.104) |
| **Quest Journal Overhaul** | [jpsteel/skyrim-questjournal](https://github.com/jpsteel/skyrim-questjournal) · [Nexus 141295](https://www.nexusmods.com/skyrimspecialedition/mods/141295) | GPL-3.0 | CommonLibSSE-NG 13.1 + **SKSE 2.3.x self-loading translation fix** (fixes raw `$QUESTS` / `$SHOW_MAP` UI keys) | [**v1.2.0-skyrim-1.7.104-r2**](https://github.com/samuelsluiter-cyber/skyrim-questjournal/releases/tag/v1.2.0-skyrim-1.7.104-r2) |
| **Skyrim Character Sheet** | [mlthelama/SkyrimCharacterSheet](https://github.com/mlthelama/SkyrimCharacterSheet) · [Nexus 56069](https://www.nexusmods.com/skyrimspecialedition/mods/56069) | GPL-3.0 | **Merged upstream ([PR #46](https://github.com/mlthelama/SkyrimCharacterSheet/pull/46))!** `RE::MenuEventHandlerEx` 1.7.99+ fix — official **v1.1.5.1** live-verified on 1.7.104 | [**Official v1.1.5.1 (Upstream)**](https://github.com/mlthelama/SkyrimCharacterSheet/releases/tag/1.1.5.1) |
| **Dual Wield Parrying SKSE** | [DennisSoemers/DualWieldParryingSKSE](https://github.com/DennisSoemers/DualWieldParryingSKSE) · [Nexus 85505](https://www.nexusmods.com/skyrimspecialedition/mods/85505) | Apache-2.0 | CommonLibSSE-NG 13.1 rebuild + runtime-safe keyboard state check (verified live on 1.7.104) | [**v1.7.0-skyrim-1.7.104**](https://github.com/samuelsluiter-cyber/DualWieldParryingSKSE/releases/tag/v1.7.0-skyrim-1.7.104) |
| **Glow Be Gone SKSE Updated** | [gottyduke/GlowBeGoneSSE](https://github.com/gottyduke/GlowBeGoneSSE) · [Nexus 34148](https://www.nexusmods.com/skyrimspecialedition/mods/34148) | MIT | **Merged upstream ([PR #1](https://github.com/gottyduke/GlowBeGoneSSE/pull/1))!** CommonLibSSE-NG 13.1 rebuild + `ForEachResult` & `AddTask` lambda updates (`LoadGame` hooks verified live) | [**v1.4.2-skyrim-1.7.104**](https://github.com/samuelsluiter-cyber/GlowBeGoneSSE/releases/tag/v1.4.2-skyrim-1.7.104) |
| **Sure of Stealing Expanded** | [AirWolf359/SureOfStealing](https://github.com/AirWolf359/SureOfStealing) · [Nexus 93682](https://www.nexusmods.com/skyrimspecialedition/mods/93682) | GPL-3.0 | Rebuilt v2.0.0 against CommonLibSSE-NG 13.1 (all 4 activation/pickup vfunc hooks verified live) | [**v2.0.0-skyrim-1.7.104**](https://github.com/samuelsluiter-cyber/SureOfStealing/releases/tag/v2.0.0-skyrim-1.7.104) |
| **Take a Peek (`keyholepeekmenu`)** | [SeaSparrowOG/jayserpa-take-a-peek-imenu-ng](https://github.com/SeaSparrowOG/jayserpa-take-a-peek-imenu-ng) · [Nexus 66908](https://www.nexusmods.com/skyrimspecialedition/mods/66908) | Apache-2.0 | Rebuilt v1.4.0 against CommonLibSSE-NG 13.1 (`SKSEPluginLoad`, preserves custom logger, case-safe includes) | [**v1.4.0-skyrim-1.7.104**](https://github.com/samuelsluiter-cyber/jayserpa-take-a-peek-imenu-ng/releases/tag/v1.4.0-skyrim-1.7.104) |
| **A Closer Look NG** | [WaterFace/ACloserLook-NG](https://github.com/WaterFace/ACloserLook-NG) · [Nexus 76067](https://www.nexusmods.com/skyrimspecialedition/mods/76067) | MIT | Rebuilt v1.0.0 against CommonLibSSE-NG 13.1 (all 3 camera state hooks + Papyrus class verified live) | [**v1.0.0-skyrim-1.7.104**](https://github.com/samuelsluiter-cyber/ACloserLook-NG/releases/tag/v1.0.0-skyrim-1.7.104) |
| **Dialogue More NPC Info** | [mlthelama/DialogueMoreNPCInfo](https://github.com/mlthelama/DialogueMoreNPCInfo) · [Nexus 71866](https://www.nexusmods.com/skyrimspecialedition/mods/71866) | GPL-3.0 | **Merged upstream ([PR #16](https://github.com/mlthelama/DialogueMoreNPCInfo/pull/16))!** CommonLibSSE-NG 13.1 + runtime-safe `RE::VTABLE_DialogueMenu[0]` — official **v1.0.9.2** released | [**Official v1.0.9.2 (Upstream)**](https://github.com/mlthelama/DialogueMoreNPCInfo/releases/tag/1.0.9.2) |
| **Sky Reflection Fix** | [doodlum/SkyReflectionFix](https://github.com/doodlum/SkyReflectionFix) · [Nexus 110604](https://www.nexusmods.com/skyrimspecialedition/mods/110604) | GPL-3.0 | CommonLibSSE-NG 13.1 rebuild; verified `TESWaterReflections::Update + 0x1CA` (`32160` → `37771`) byte-exact & live on 1.7.104 | [**v1.0.1-skyrim-1.7.104**](https://github.com/samuelsluiter-cyber/SkyReflectionFix/releases/tag/v1.0.1-skyrim-1.7.104) |
| **Shadow Boost** | [doodlum/skyrim-shadow-boost](https://github.com/doodlum/skyrim-shadow-boost) · [Nexus 73133](https://www.nexusmods.com/skyrimspecialedition/mods/73133) | GPL-3.0 | CommonLibSSE-NG 13.1 rebuild + single `AllocTrampoline(64)` fix (prevents 13.1 double-alloc crash); both call hooks + `Init3D` DXGI detour verified live on 1.7.104 | [**v1.3.0-skyrim-1.7.104**](https://github.com/samuelsluiter-cyber/skyrim-shadow-boost/releases/tag/v1.3.0-skyrim-1.7.104) |

### Installation
1. Install the original mod from Nexus Mods as usual (for meshes, scripts, SWFs, ESPs, and translations).
2. Download the matching release zip from the table above and overwrite the `.dll` inside `Data/SKSE/Plugins/` (or install it as a higher-priority override in MO2/Vortex).
3. Ensure **SKSE 2.3.1+** and **Address Library for SKSE Plugins (1.7.x)** are installed.

---

## Technical Notes for Mod Authors & Porters (Skyrim 1.7.99+ / 1.7.104)

If you are porting other open-source SKSE plugins to Skyrim 1.7.x, three recurring pitfalls explain most breakages:

### 1. `PlayerInputHandler` & `MenuEventHandler` VTable Shift in 1.7.99+
Skyrim **1.7.99** inserted two virtual functions (`ProcessMotionGesture` at slot `0x02` and `ProcessSixaxis` at slot `0x03`) into both `RE::PlayerInputHandler` and `RE::MenuEventHandler`:

- **Hooking a `PlayerInputHandler` subclass (e.g. `SprintHandler::ProcessButton`)**:
  A naive recompile against CommonLibSSE-NG 13.1 that leaves `write_vfunc(0x04, ...)` intact will hook the wrong slot on 1.7.99+ (`0x04` is now `ProcessThumbstick`, while `ProcessButton` moved to **`0x06`**). Adjust dynamically at runtime:
  ```cpp
  std::size_t idx = 0x04;
  if (REL::Module::IsAtLeast(SKSE::RUNTIME_SSE_1_7_99)) {
      idx += RE::PlayerInputHandler::kAE1799AddedVFuncCount; // +2 -> 0x06
  }
  ```
- **Subclassing `RE::MenuEventHandler` (e.g. custom Scaleform menus)**:
  CommonLibSSE-NG 13.1 provides [`RE::MenuEventHandlerEx`](https://github.com/alandtse/CommonLibSSE-NG/blob/main/include/RE/M/MenuEventHandlerEx.h), which synthesizes a runtime-accurate vtable for SE, AE 1.6.x (`0x05`), AE 1.7.99+ (`0x07`), and VR (`0x08`). Inherit `RE::MenuEventHandlerEx` and pass `Handler()` to `RE::MenuControls::RegisterHandler` / `RemoveHandler`.

### 2. SKSE 2.3.x & Raw `$KEYS` in DLL-Only Mods
SKSE 2.3.x only auto-loads `Interface/Translations/<Name>_<LANG>.txt` for loaded `.esp`/`.esm`/`.esl` plugins. DLL-only mods without a plugin file (such as *Quest Journal Overhaul*) therefore display raw `$KEYS` unless the DLL loads its own UTF-16LE translation file into `RE::BSScaleformTranslator` at `kDataLoaded` (using `insert()` so user overrides win). See [`src/Translation.cpp`](https://github.com/samuelsluiter-cyber/skyrim-questjournal/blob/skyrim-1.7.104/src/Translation.cpp) for a clean drop-in reference.

### 3. Reproducible Cross-Compilation on macOS / Linux (`clang-cl` + `xwin`)
Every DLL here was built without Windows or Visual Studio using LLVM (`clang-cl`, `lld-link`, `llvm-rc`, `llvm-mt`), CMake, Ninja, `xwin`, and `CommonLibSSE-NG/cmake/toolchain-linux-clangcl.cmake`. Each fork includes a self-contained `BUILD-1.7.md` with exact copy-paste build commands for both MSVC and `clang-cl` + `xwin`.

---

## SHA-256 Checksums

| DLL | SHA-256 |
|---|---|
| `ENBHelperSE.dll` | `6e36715d59c6a0c7616158fd833c015f535343147051b9e2dddaf0f83caa47a8` |
| `PayloadInterpreter.dll` | `d99c42c5a5c5c70dd05ecb63d2a4df9c68fb9a607c3a63d4e91452855196d760` |
| `TK_Dodge_RE.dll` | `2b9637d7569c4b1e7e355723f0c8cf93000a8ab72e9576a31e8b174c7561aea9` |
| `QuestJournalOverhaul.dll` (r2) | `43a4d12ace8468ef6d8a1c8884d94894c6ef450f8da5577cf1d786a14d618905` |
| `SkyrimCharacterSheet.dll` (fork v1.1.4; use official v1.1.5.1 upstream) | `a6d8da9355087cd77dd535fd8491c1f6976a6c883d399248aef6af2fbd6dbe69` |
| `DualWieldParryingSKSE.dll` | `180ee9cfa6f26484e43aaeb69e157de4a4330f9b3a0b7f8c8e6b0a3434cc267a` |
| `GlowBeGoneSSE.dll` | `b852845519a3e4919c896aaa556424781a748b3a84d8a139fde4b6eebf51098e` |
| `SureOfStealing.dll` | `8a92ea4b9deba70c8f07a167b1ef9532b06b5e613ed200bbe1c19685b6d2e0dc` |
| `keyholepeekmenu.dll` | `e5cc3259c833c06329c3ae1a457e74bf026d0455c02dfe13438457018180e21f` |
| `ACloserLook-NG.dll` | `38835a0f1a0ab588f8a37f4306d3cf4697d5c267e631ece59ba276c3c1fef56c` |
| `DialogueMoreNPCInfo.dll` (fork v1.0.8; use official v1.0.9.2 upstream) | `064da4508570d71d01267f342ffa40135db7c0fab70aa64b5c0a606f95d2dabf` |
| `SkyReflectionFix.dll` | `136eb7f5ba90e7b2791a7250b9df7597e0a84fb8118c7f8a8c4bd2ab6e5626c1` |
| `ShadowBoost.dll` | `06a5874483810687645bb6d7907b13694e4b1dae64794fb0329d5a106fc9a674` |

---

## Request a Mod / Report an Issue

Missing an open-source SKSE plugin on Skyrim 1.7.104? Open an [Issue](https://github.com/samuelsluiter-cyber/skyrim-1.7-ports/issues) with the Nexus link and upstream GitHub repository (must have a permissive/GPL open-source license and use CommonLibSSE / Address Library).

All credit for the mods themselves goes to their respective original authors. Maintained by [Samuel Sluiter](https://samuelsluiter-cyber.github.io/) ([`@samuelsluiter-cyber`](https://github.com/samuelsluiter-cyber)).
