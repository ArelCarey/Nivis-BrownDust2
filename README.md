<div align="center">

# Nivis

**Brown Dust 2 utility & tactical assistant for Windows x64 (PC).**

<p>
  <b>English</b> &nbsp;|&nbsp;
  <a href="./README.zh-CN.md">简体中文</a> &nbsp;|&nbsp;
  <a href="./README.zh-TW.md">繁體中文</a> &nbsp;|&nbsp;
  <a href="./README.ja.md">日本語</a>
</p>

<p>
  <a href="https://discord.gg/bD4PcgvSU">
    <img src="https://img.shields.io/badge/Discord-Join%20Server-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Join Discord" />
  </a>
  <img src="https://img.shields.io/badge/v1.0.0-111111?style=for-the-badge" alt="v1.0.0" />
</p>

</div>

---

## Before You Start

- **Discord server membership is required to install:**
  <a href="https://discord.gg/bD4PcgvSU"><img src="https://img.shields.io/badge/Discord-Join-5865F2?style=flat-square&logo=discord&logoColor=white" alt="Discord" align="absmiddle" /></a>
- The first time you deploy, your browser will open to verify that your Discord account is in the server. Your login is cached locally after that, so future updates won't ask again (to switch accounts, click `清除 Discord 登录缓存` in `Nivis.exe`).
- Every release checks for updates on startup. When a new version is out, an in-game notice will tell you to close the game and run `Nivis.exe` to update.

## Setup, Update & Uninstall

1. Join the Discord server above and make sure Brown Dust 2 is closed.
2. Run `Nivis.exe` (requests Administrator privileges via UAC). It detects your game folder automatically from the launcher registry; if you moved your game folder manually, click **Select Game Folder (`手动选择游戏目录`)** and pick the folder containing `BrownDust II.exe`.
3. Click **One-Click Deploy / Update (`一键部署 / 更新插件`)** and wait until installation finishes, then close `Nivis.exe`.
4. **No need to run `Nivis.exe` on every launch:** start Brown Dust 2 normally from the official PC launcher or Steam. The **Nivis** panel appears automatically in the top-left corner once the game loads.
5. **Updating / Clean Uninstall:** to update, close the game, open `Nivis.exe`, and click **One-Click Deploy / Update (`一键部署 / 更新插件`)** again. To remove everything and restore a clean game folder, click **One-Click Uninstall (`一键卸载清理`)**.

**Default Hotkeys**
- `F5` — Toggle **Main Story Autopilot**
- `F6` — **Solve & Apply Formation Now** (during player battle planning)
- `F7` — Toggle **Auto-Apply Formation** on each turn
- `F8` — Show / Hide the **Nivis Panel** (drag by the top bar, or collapse into a mini floating bar)
- `F9` — Toggle **Auto-Skip Story**

---

## Features

### Main Story Autopilot (`F5`)
Hands-free progression through Main Story and Character Packs. Each sub-option can be toggled individually:
- **Auto Quest Navigation & Interaction** — Runs to your tracked main quest objective, interacts with NPCs/triggers, accepts/turns in quests, and confirms map transitions.
- **Auto Field Puzzles & Gimmicks** — Solves ordered magic devices, gate switches, carry/pressure-plate puzzles, search clues, and number keypad locks automatically.
- **Auto Story Skip** — Skips dialogues, cutscenes, and story choices while autopilot is running.
- **Auto Battle & Settlement** — Solves and starts battle turns automatically, then clicks through victory and reward screens to keep moving.

### Smart Combat Solver (`F6` / `F7`)
Active only during normal player planning turns (automatically stays off in Battle Replays and Last Night):
- **Joint Grid Placement + Turn Order + Skill Pre-Use** — Reads current SP, unit stats, elemental advantage, chain multipliers, knockback collision paths, and telegraphed enemy attacks, then places your units on the grid, orders your sequence (Buffers / Debuffers / Knockback grouping first → Chain builders → Main DPS), and switches costumes to reserve the best skills within your SP budget.
- **Four Combat Modes**:
  - **Balanced (`均衡`)** — Balances turn clear speed and team safety (default)
  - **Damage (`伤害`)** — Maximizes single-turn burst for one-turn clears
  - **Boss (`Boss`)** — Maximizes total turn damage for high-HP bosses like Fiend Hunter and Guild Raid
  - **Survival (`生存`)** — Keeps squishy carries out of lethal enemy AoE lanes and lets tanks soak incoming hits
- **Flexible Control** — Turn on **Auto-Apply (`自动布阵`, `F7`)** to set up the board automatically each turn while letting you press Start, add **Auto-Start (`自动开战`)** for full auto-combat, or click **Preview (`预览`)** to inspect the recommended grid, predicted kills, damage, incoming counter-damage, and SP cost without touching your current board.

### Local Skin & Lobby Unlocker
Pure client-side visual unlock — never sends unlock or equip packets to the server for unowned skins:
- **Character Costumes & Prestige Skins** — Displays all costumes and Prestige Skins in the character wardrobe and lets you equip them locally in both field exploration and battles. Your selections are saved locally across game restarts.
- **Home Lobby Cutscenes & Interactions** — Unlocks all standing illustrations, skill cutscenes, and interactive skin scenes in the Home Lobby settings menu.
- Includes one-click **Equip All Skins (`一键穿戴全部皮肤`)**, **Refresh (`刷新列表`)**, and **Restore Defaults (`还原默认`)** buttons.

### Instant Story Skip (`F9`)
Skips story content immediately without confirmation popups:
- **Visual Novel Dialogues** — Skips Main, Sub, Event, and Character story talks and story videos.
- **Scene Cutscenes** — Skips field and chapter timelines while leaving battle skill cutscenes and gacha pull animations untouched.
- **Field & Battle Balloons** — Skips quest and combat talk balloons without interfering with Inns, Shops, or wandering merchants.
- **Auto Dialogue Choices** — Picks dialogue branches automatically, and always chooses the highest-affection answer in **Glupy Diner** encounters.
