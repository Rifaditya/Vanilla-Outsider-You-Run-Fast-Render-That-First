<p align="center">
  <a href="https://discord.gg/EV99bgAFqb"><img src="https://img.shields.io/badge/Discord-Join_Community-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Join Discord"></a>
  <a href="https://modrinth.com/mod/fabric-api"><img src="https://img.shields.io/badge/Requires-Fabric_API-blue?style=for-the-badge&logo=fabric" alt="Requires Fabric API"></a>
  <a href="https://modrinth.com/mod/dasik-library"><img src="https://img.shields.io/badge/Requires-Dasik_Library-purple?style=for-the-badge&logo=modrinth" alt="Requires Dasik Library"></a>
  <img src="https://img.shields.io/badge/Environment-Client_%26_Server-success?style=for-the-badge" alt="Client and Server">
  <img src="https://img.shields.io/badge/Language-Java_25-orange?style=for-the-badge&logo=java" alt="Java 25">
  <a href="https://rifaditya.github.io/DSRL/license.html"><img src="https://img.shields.io/badge/License-DSRL_v1.0-green?style=for-the-badge" alt="License DSRL v1.0"></a>
  <img src="https://img.shields.io/badge/Minecraft-26.1.2%20|%2026.2%20|%2026.3-brightgreen?style=for-the-badge" alt="Minecraft 26.1.2 to 26.3">
</p>

# You Run Fast, Render That First

> **"Render what's ahead, not what's behind."**

When traveling quickly across Minecraft worlds by Elytra, ice boat, mount, or Sprint/Speed effects, vanilla sorts chunk compilation radially around the camera — spending thread time meshing and generating terrain behind you while forward horizon chunks lag behind.

**You Run Fast, Render That First** aligns both client-side chunk meshing queues and server-side predictive chunk ticket scheduling along your active velocity vector while dynamically conserving rear/lateral chunk budget so server TPS stays smooth.

Part of the **Vanilla Outsider Collection** — mods designed to refine vanilla gameplay mechanics.

> [!NOTE]
> **1 Jar 1 Version Policy & Dependencies:**
> - **1 Jar 1 Version Policy:** I build **1 dedicated JAR for each Minecraft version** (`26.1.2`, `26.2`, `26.3`). Download the exact build matching your Minecraft version.
> - **Required Dependencies:** Requires **[Fabric API](https://modrinth.com/mod/fabric-api)** and **[Dasik Library](https://modrinth.com/mod/dasik-library)**.
> - **Flexible Deployment:** Works client-only (prioritizes forward chunk meshing on any vanilla server), server-only (predictive loading ahead of fast players for vanilla clients), or installed on both sides for full synergy.

---

## Features

### Client-Side Velocity-Biased Chunk Meshing
- **Directional Distance Scoring (`CompileTaskDynamicQueueMixin` & `SectionTaskDynamicQueueMixin`):** Replaces strictly radial camera distance sorting with an anisotropic dot-product bias computed from `ClientVelocityTracker` and `AnisotropicDistanceHelper`.
- **Forward Horizon First:** Chunk compile tasks inside your movement cone rise to the top of the queue automatically whenever your speed exceeds `yourunfast:min_speed_threshold_pct` (default `0.20` blocks/tick).

### Server-Side Predictive Chunk Loading & Budget Conservation
- **Predictive Forward Loading (`ForwardTicketManager`):** Tracks player speed vectors (`VelocityCalculator`) and schedules forward loading tickets along your path ahead of rapid movement.
- **Adaptive Chunk Budget Conservation (`ServerBudgetManager`):** Dynamically trims rear/lateral excess ticket overhead under high travel velocity (`yourunfast:budget_conservation`) so total server chunk load stays balanced and avoids TPS spikes.
- **100% Vanilla Shaders & Fog Preservation:** Touches zero shaders, lighting engines, fog rendering, or vertex pipelines — compatible with Sodium, Iris, ImmediatelyFast, Lithium, Distant Horizons, and Bobby.

---

## In-Game Commands (`/yourunfast`)

| Command | Description |
| :--- | :--- |
| `/yourunfast help` | Display command usage reference |
| `/yourunfast status` | Inspect real-time speed vector, forward lead multiplier, active tickets, and queue stats |
| `/yourunfast get <rule>` | Inspect an individual setting (`enabled`, `lead_multiplier`, `budget_conservation`, `min_speed`, `debug_mode`) |
| `/yourunfast set <rule> <value>` | Update any setting live |
| `/yourunfast reset` | Restore default settings |
| `/yourunfast reload` | Reload active configuration |

---

## Configuration (Native Game Rules)

> [!IMPORTANT]
> **Per-World GameRules:**
> All settings are registered under `YouRunFastGameRules` and persist per world via **Edit Game Rules** or `/gamerule`.

| GameRule Key | Default | Range | Description |
| :--- | :---: | :---: | :--- |
| `yourunfast:enabled` | `true` | `true` / `false` | Master toggle for velocity-biased chunk prioritization |
| `yourunfast:forward_lead_multiplier` | `100` | `0` – `300` | Percentage scale for forward ticket lead distance (`100` = `1.0x`) |
| `yourunfast:budget_conservation` | `true` | `true` / `false` | Dynamically trims lateral/rear overhead during high-speed travel |
| `yourunfast:min_speed_threshold_pct` | `20` | `>= 0` | Speed threshold in hundredths of blocks/tick (`20` = `0.20 b/t`) to activate directional priority |
| `yourunfast:debug_mode` | `false` | `true` / `false` | Enables diagnostic logging and speed stats |

---

## Compatibility & Supported Anchors

| Dimension | Status |
| :--- | :--- |
| **Singleplayer** | Client meshing + internal server predictive loading |
| **Client-Only on Vanilla Servers** | Prioritizes forward meshing of received chunks |
| **Server-Only with Vanilla Clients** | Pre-loads chunks ahead of fast players automatically |
| **MC `26.1.2`, `26.2`, `26.3`** | Supported (Java `25`, builds `1.0.6+26.1.2`, `1.0.6+26.2`, `1.0.6+26.3`) |

---

## Install Instructions

1. Install Fabric Loader, **[Fabric API](https://modrinth.com/mod/fabric-api)**, and **[Dasik Library](https://modrinth.com/mod/dasik-library)**.
2. Place the **You Run Fast, Render That First** JAR matching your Minecraft version inside `.minecraft/mods`.
3. Configure live settings anytime with `/gamerule yourunfast:...` or `/yourunfast status`.

---

## Support & Credits

<p align="center">
  <a href="https://ko-fi.com/dasikigaijin/tip"><img src="https://img.shields.io/badge/Ko--fi-Support%20Me-FF5E5B?style=for-the-badge&logo=ko-fi&logoColor=white" alt="Ko-fi"></a>
  <a href="https://sociabuzz.com/dasikigaijin/tribe"><img src="https://img.shields.io/badge/SocioBuzz-Local_Support-7BB32E?style=for-the-badge" alt="SocioBuzz"></a>
  <a href="https://saweria.co/DasikIgaijinn"><img src="https://img.shields.io/badge/Saweria-Local_Support-FFA500?style=for-the-badge" alt="Saweria"></a>
</p>

> [!NOTE]
> **Indonesian Users:** SocioBuzz and Saweria support local payment methods (Gopay, OVO, Dana, etc.) if you want to support me without using PayPal or Ko-fi.

| Role | Author / Link |
| :--- | :--- |
| **Creator / Author** | **Dasik** (Rifaditya) |
| **Community** | [Official Discord](https://discord.gg/EV99bgAFqb) |
| **Collection** | Vanilla Outsider Collection |
| **License** | [Dasik Source-on-Request License (DSRL v1.0)](https://rifaditya.github.io/DSRL/license.html) |
| **Source & Issues** | [GitHub Repository](https://github.com/Rifaditya/You-Run-Fast-Render-That-First) |
| **Documentation** | [Official Studio Docs](https://dasik-mc-studio.pages.dev/you-run-fast-render-that-first/) |

> [!IMPORTANT]
> **Modpack Permissions & Distribution:**<br>
> You are welcome to include this mod in any modpack on active official platforms. However, the mod file must be downloaded directly through official distribution channels (**Modrinth** or **CurseForge**). Re-uploading, mirroring, or redistributing the original mod JAR to third-party mirror sites, scraper portals, or unauthorized launchers is prohibited.
> <br><br>
> **License & Fork Guidelines (DSRL v1.0):**<br>
> This project is licensed under [**DSRL v1.0**](https://rifaditya.github.io/DSRL/license.html). Substantial forks or community ports must credit Dasik (Rifaditya), remain under **DSRL v1.0**, and use a distinct name, ID, and icon.<br>
> **Zero-change 1:1 re-uploads or clone forks without meaningful functional changes are not permitted.**

---

<p align="center">
  <strong>Made for the Minecraft community</strong><br>
  <em>Part of the Vanilla Outsider Collection</em><br>
  <em>Description last updated: December 16, 2026</em>
</p>