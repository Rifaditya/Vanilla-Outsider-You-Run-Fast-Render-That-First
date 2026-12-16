<p align="center">
  <a href="https://discord.gg/EV99bgAFqb"><img src="https://img.shields.io/badge/Discord-Join_Community-5865F2?style=for-the-badge&amp;logo=discord&amp;logoColor=white" alt="Join Discord"></a>
  <a href="https://modrinth.com/mod/fabric-api"><img src="https://img.shields.io/badge/Requires-Fabric_API-blue?style=for-the-badge&amp;logo=fabric" alt="Requires Fabric API"></a>
  <a href="https://modrinth.com/mod/dasik-library"><img src="https://img.shields.io/badge/Requires-Dasik_Library-purple?style=for-the-badge&amp;logo=modrinth" alt="Requires Dasik Library"></a>
  <img src="https://img.shields.io/badge/Environment-Client_%26_Server-success?style=for-the-badge" alt="Client and Server">
  <img src="https://img.shields.io/badge/Language-Java_25-orange?style=for-the-badge&amp;logo=java" alt="Java 25">
  <a href="https://rifaditya.github.io/DSRL/license.html"><img src="https://img.shields.io/badge/License-DSRL_v1.0-green?style=for-the-badge" alt="License DSRL v1.0"></a>
  <img src="https://img.shields.io/badge/Minecraft-26.1.2%20|%2026.2%20|%2026.3-brightgreen?style=for-the-badge" alt="Minecraft 26.1.2 to 26.3">
</p>
<h2>You Run Fast, Render That First</h2>
<blockquote><p><strong>"Render what's ahead, not what's behind."</strong></p></blockquote>
<p>When traveling quickly across Minecraft worlds by Elytra, ice boat, mount, or Sprint/Speed effects, vanilla sorts chunk compilation radially around the camera — spending thread time meshing and generating terrain behind you while forward horizon chunks lag behind.</p>
<p><strong>You Run Fast, Render That First</strong> aligns both client-side chunk meshing queues and server-side predictive chunk ticket scheduling along your active velocity vector while dynamically conserving rear/lateral chunk budget so server TPS stays smooth.</p>
<p>Part of the <strong>Vanilla Outsider Collection</strong> — mods designed to refine vanilla gameplay mechanics.</p>
<blockquote><p><strong>1 Jar 1 Version Policy &amp; Dependencies:</strong> - <strong>1 Jar 1 Version Policy:</strong> I build <strong>1 dedicated JAR for each Minecraft version</strong> (<code>26.1.2</code>, <code>26.2</code>, <code>26.3</code>). Download the exact build matching your Minecraft version. - <strong>Required Dependencies:</strong> Requires <strong><a href="https://modrinth.com/mod/fabric-api">Fabric API</a></strong> and <strong><a href="https://modrinth.com/mod/dasik-library">Dasik Library</a></strong>. - <strong>Flexible Deployment:</strong> Works client-only (prioritizes forward chunk meshing on any vanilla server), server-only (predictive loading ahead of fast players for vanilla clients), or installed on both sides for full synergy.</p></blockquote>
<hr>
<h2>Features</h2>
<h3>Client-Side Velocity-Biased Chunk Meshing</h3>
<ul>
  <li><strong>Directional Distance Scoring (<code>CompileTaskDynamicQueueMixin</code> &amp; <code>SectionTaskDynamicQueueMixin</code>):</strong> Replaces strictly radial camera distance sorting with an anisotropic dot-product bias computed from <code>ClientVelocityTracker</code> and <code>AnisotropicDistanceHelper</code>.</li>
  <li><strong>Forward Horizon First:</strong> Chunk compile tasks inside your movement cone rise to the top of the queue automatically whenever your speed exceeds <code>yourunfast:min_speed_threshold_pct</code> (default <code>0.20</code> blocks/tick).</li>
</ul>
<h3>Server-Side Predictive Chunk Loading &amp; Budget Conservation</h3>
<ul>
  <li><strong>Predictive Forward Loading (<code>ForwardTicketManager</code>):</strong> Tracks player speed vectors (<code>VelocityCalculator</code>) and schedules forward loading tickets along your path ahead of rapid movement.</li>
  <li><strong>Adaptive Chunk Budget Conservation (<code>ServerBudgetManager</code>):</strong> Dynamically trims rear/lateral excess ticket overhead under high travel velocity (<code>yourunfast:budget_conservation</code>) so total server chunk load stays balanced and avoids TPS spikes.</li>
  <li><strong>100% Vanilla Shaders &amp; Fog Preservation:</strong> Touches zero shaders, lighting engines, fog rendering, or vertex pipelines — compatible with Sodium, Iris, ImmediatelyFast, Lithium, Distant Horizons, and Bobby.</li>
</ul>
<hr>
<h2>In-Game Commands (<code>/yourunfast</code>)</h2>
<table>
  <thead>
    <tr>
      <th>Command</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>/yourunfast help</code></td>
      <td>Display command usage reference</td>
    </tr>
    <tr>
      <td><code>/yourunfast status</code></td>
      <td>Inspect real-time speed vector, forward lead multiplier, active tickets, and queue stats</td>
    </tr>
    <tr>
      <td><code>/yourunfast get <rule></code></td>
      <td>Inspect an individual setting (<code>enabled</code>, <code>lead_multiplier</code>, <code>budget_conservation</code>, <code>min_speed</code>, <code>debug_mode</code>)</td>
    </tr>
    <tr>
      <td><code>/yourunfast set <rule> <value></code></td>
      <td>Update any setting live</td>
    </tr>
    <tr>
      <td><code>/yourunfast reset</code></td>
      <td>Restore default settings</td>
    </tr>
    <tr>
      <td><code>/yourunfast reload</code></td>
      <td>Reload active configuration</td>
    </tr>
  </tbody>
</table>
<hr>
<h2>Configuration (Native Game Rules)</h2>
<blockquote><p><strong>Per-World GameRules:</strong> All settings are registered under <code>YouRunFastGameRules</code> and persist per world via <strong>Edit Game Rules</strong> or <code>/gamerule</code>.</p></blockquote>
<table>
  <thead>
    <tr>
      <th>GameRule Key</th>
      <th>Default</th>
      <th>Range</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>yourunfast:enabled</code></td>
      <td><code>true</code></td>
      <td><code>true</code> / <code>false</code></td>
      <td>Master toggle for velocity-biased chunk prioritization</td>
    </tr>
    <tr>
      <td><code>yourunfast:forward_lead_multiplier</code></td>
      <td><code>100</code></td>
      <td><code>0</code> – <code>300</code></td>
      <td>Percentage scale for forward ticket lead distance (<code>100</code> = <code>1.0x</code>)</td>
    </tr>
    <tr>
      <td><code>yourunfast:budget_conservation</code></td>
      <td><code>true</code></td>
      <td><code>true</code> / <code>false</code></td>
      <td>Dynamically trims lateral/rear overhead during high-speed travel</td>
    </tr>
    <tr>
      <td><code>yourunfast:min_speed_threshold_pct</code></td>
      <td><code>20</code></td>
      <td><code>>= 0</code></td>
      <td>Speed threshold in hundredths of blocks/tick (<code>20</code> = <code>0.20 b/t</code>) to activate directional priority</td>
    </tr>
    <tr>
      <td><code>yourunfast:debug_mode</code></td>
      <td><code>false</code></td>
      <td><code>true</code> / <code>false</code></td>
      <td>Enables diagnostic logging and speed stats</td>
    </tr>
  </tbody>
</table>
<hr>
<h2>Compatibility &amp; Supported Anchors</h2>
<table>
  <thead>
    <tr>
      <th>Dimension</th>
      <th>Status</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Singleplayer</strong></td>
      <td>Client meshing + internal server predictive loading</td>
    </tr>
    <tr>
      <td><strong>Client-Only on Vanilla Servers</strong></td>
      <td>Prioritizes forward meshing of received chunks</td>
    </tr>
    <tr>
      <td><strong>Server-Only with Vanilla Clients</strong></td>
      <td>Pre-loads chunks ahead of fast players automatically</td>
    </tr>
    <tr>
      <td><strong>MC <code>26.1.2</code>, <code>26.2</code>, <code>26.3</code></strong></td>
      <td>Supported (Java <code>25</code>, builds <code>1.0.6+26.1.2</code>, <code>1.0.6+26.2</code>, <code>1.0.6+26.3</code>)</td>
    </tr>
  </tbody>
</table>
<hr>
<h2>Install Instructions</h2>
<ol>
  <li>Install Fabric Loader, <strong><a href="https://modrinth.com/mod/fabric-api">Fabric API</a></strong>, and <strong><a href="https://modrinth.com/mod/dasik-library">Dasik Library</a></strong>.</li>
  <li>Place the <strong>You Run Fast, Render That First</strong> JAR matching your Minecraft version inside <code>.minecraft/mods</code>.</li>
  <li>Configure live settings anytime with <code>/gamerule yourunfast:...</code> or <code>/yourunfast status</code>.</li>
</ol>
<hr>
<h2>Support &amp; Credits</h2>
<p align="center">
  <a href="https://ko-fi.com/dasikigaijin/tip"><img src="https://img.shields.io/badge/Ko--fi-Support%20Me-FF5E5B?style=for-the-badge&amp;logo=ko-fi&amp;logoColor=white" alt="Ko-fi"></a>
  <a href="https://sociabuzz.com/dasikigaijin/tribe"><img src="https://img.shields.io/badge/SocioBuzz-Local_Support-7BB32E?style=for-the-badge" alt="SocioBuzz"></a>
  <a href="https://saweria.co/DasikIgaijinn"><img src="https://img.shields.io/badge/Saweria-Local_Support-FFA500?style=for-the-badge" alt="Saweria"></a>
</p>
<blockquote><p><strong>Indonesian Users:</strong> SocioBuzz and Saweria support local payment methods (Gopay, OVO, Dana, etc.) if you want to support me without using PayPal or Ko-fi.</p></blockquote>
<table>
  <thead>
    <tr>
      <th>Role</th>
      <th>Author / Link</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Creator / Author</strong></td>
      <td><strong>Dasik</strong> (Rifaditya)</td>
    </tr>
    <tr>
      <td><strong>Community</strong></td>
      <td><a href="https://discord.gg/EV99bgAFqb">Official Discord</a></td>
    </tr>
    <tr>
      <td><strong>Collection</strong></td>
      <td>Vanilla Outsider Collection</td>
    </tr>
    <tr>
      <td><strong>License</strong></td>
      <td><a href="https://rifaditya.github.io/DSRL/license.html">Dasik Source-on-Request License (DSRL v1.0)</a></td>
    </tr>
    <tr>
      <td><strong>Source &amp; Issues</strong></td>
      <td><a href="https://github.com/Rifaditya/You-Run-Fast-Render-That-First">GitHub Repository</a></td>
    </tr>
    <tr>
      <td><strong>Documentation</strong></td>
      <td><a href="https://dasik-mc-studio.pages.dev/you-run-fast-render-that-first/">Official Studio Docs</a></td>
    </tr>
  </tbody>
</table>
<blockquote><p><strong>Modpack Permissions &amp; Distribution:</strong><br> You are welcome to include this mod in any modpack on active official platforms. However, the mod file must be downloaded directly through official distribution channels (<strong>Modrinth</strong> or <strong>CurseForge</strong>). Re-uploading, mirroring, or redistributing the original mod JAR to third-party mirror sites, scraper portals, or unauthorized launchers is prohibited. <br><br> <strong>License &amp; Fork Guidelines (DSRL v1.0):</strong><br> This project is licensed under <a href="https://rifaditya.github.io/DSRL/license.html"><strong>DSRL v1.0</strong></a>. Substantial forks or community ports must credit Dasik (Rifaditya), remain under <strong>DSRL v1.0</strong>, and use a distinct name, ID, and icon.<br> <strong>Zero-change 1:1 re-uploads or clone forks without meaningful functional changes are not permitted.</strong></p></blockquote>
<hr>
<p align="center">
  <strong>Made for the Minecraft community</strong><br>
  <em>Part of the Vanilla Outsider Collection</em><br>
  <em>Description last updated: December 16, 2026</em>
</p>