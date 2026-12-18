<div align="center">

<a href="https://korivash.com"><img src="assets/korivash-banner.jpg" width="100%" alt="Korivash" /></a>

<a href="https://korivash.com"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&amp;weight=500&amp;size=20&amp;duration=2600&amp;pause=900&amp;color=38BDF8&amp;center=true&amp;vCenter=true&amp;width=500&amp;lines=Miko+Radio+on+%7E20%2C000+Discord+servers;10+WoW+addons+on+CurseForge;Miko+Rhythm+on+Steam;I+host+browser+games+like+Ridge+of+Fate;Korivash+Station%2C+my+AI+agent+crew;I+self-host+on+one+Windows+VPS" alt="Miko Radio on ~20,000 Discord servers. 10 WoW addons on CurseForge. Miko Rhythm on Steam. I host browser games like Ridge of Fate. Korivash Station, my AI agent crew. I self-host on one Windows VPS." /></a>

[![korivash.com](https://img.shields.io/badge/korivash.com-0c1118?style=flat-square&logo=googlechrome&logoColor=38bdf8)](https://korivash.com)
[![Discord](https://img.shields.io/badge/Korivash_HQ-0c1118?style=flat-square&logo=discord&logoColor=818cf8)](https://discord.gg/YxFRuEPSxZ)
[![YouTube](https://img.shields.io/badge/YouTube-0c1118?style=flat-square&logo=youtube&logoColor=f87171)](https://www.youtube.com/@Korivash)
[![Twitch](https://img.shields.io/badge/Twitch-0c1118?style=flat-square&logo=twitch&logoColor=a78bfa)](https://twitch.tv/korivash)
[![X](https://img.shields.io/badge/@Korivash-0c1118?style=flat-square&logo=x&logoColor=e6edf3)](https://x.com/Korivash)
[![Spotify](https://img.shields.io/badge/Spotify-0c1118?style=flat-square&logo=spotify&logoColor=1db954)](https://open.spotify.com/artist/48u3iyT7qntFQvwEqBvjBQ)
<img src="https://komarev.com/ghpvc/?username=Korivash&color=0c1118&style=flat-square&label=views" alt="Profile views" />

</div>

## `$ status --live`

<sub>Every 10 minutes, a zero-dependency Node script on my VPS pulls data from my bot clusters, uptime monitors, game sites, CurseForge, GitHub and Spotify. It renders these SVGs and swaps them in atomically. If a source goes down, its card keeps the last good values.</sub>

<div align="center">

<a href="https://mikoradio.com/status"><img src="https://korivash.com/readme/miko-live.svg?v=2" width="49%" alt="Miko Radio live: servers, healthy shard clusters, listeners right now, bot uptime and 30-day uptime" /></a>
<a href="https://open.spotify.com/artist/48u3iyT7qntFQvwEqBvjBQ"><img src="https://korivash.com/readme/now-playing.svg?v=2" width="49%" alt="Spotify: what I am listening to right now, or the last track played" /></a>

<a href="https://mikoradio.com/status"><img src="https://korivash.com/readme/status-grid.svg?v=2" width="49%" alt="Project status: services, hosted games and Miko Radio monitors" /></a>
<a href="https://play.ridgeoffate.com"><img src="https://korivash.com/readme/games.svg?v=3" width="49%" alt="Games I host: Ridge of Fate, Kitty's Beachball Fantasy and SUGARGRAVE, with live status" /></a>

<a href="https://github.com/Korivash?tab=repositories"><img src="https://korivash.com/readme/github-pulse.svg?v=2" width="49%" alt="GitHub pulse: public repos, stars, forks, followers, latest push and languages" /></a>
<a href="https://korivash.com/addons/"><img src="https://korivash.com/readme/addons.svg?v=2" width="49%" alt="WoW addons: lifetime CurseForge downloads and the top five addons" /></a>

<a href="https://store.steampowered.com/app/5450190/"><img src="https://korivash.com/readme/rhythm.svg?v=3" width="49%" alt="Miko Rhythm on Steam: 59 songs, 236 charts, 40 achievements and the current version" /></a>
<a href="https://github.com/Korivash/agent-console-public"><img src="https://korivash.com/readme/crew.svg?v=2" width="49%" alt="Korivash Station: AI agent crew, VPS uptime and running apps" /></a>

</div>

## `$ ls ~/systems`

### 🌐 Games I host

I serve all three browser games from the same VPS.

| Play in your browser | About the game |
|---|---|
| [**Ridge of Fate**](https://play.ridgeoffate.com) | An Unreal Engine action game with mechs and dragons, running on WebGPU. The **v0.4.0 “Missions”** public playtest is live. Our Discord community has its own bot, **ION**. PvP duels with a server referee are in development. |
| [**Kitty's Beachball Fantasy**](https://kittysbeachballfantasy.com) | A 3D beach brawler I built with KittyVenom using Three.js. |
| [**SUGARGRAVE**](https://game.cutecatgirl.com) | KittyVenom's cute 3D action game: a cat girl with a pink magic sword. Hosted on my VPS. |

I also built [**Miko Rhythm**](#miko-rhythm), a four-lane rhythm game on Steam.

### 🎧 Miko Radio · distributed Discord music bot

**~20,000 servers · 4 shard clusters · 24 shards · 1M+ users.** Free to use. Premium lifts limits. [mikoradio.com](https://www.mikoradio.com/) · [status](https://mikoradio.com/status) · [add to Discord](https://discord.com/application-directory/1176036435523022969)

- **Audio stack.** I wrote `@mikoradio/miko`, a TypeScript client for Lavalink v4 over REST and WebSockets. It manages queues, filters and voice state per guild, starts modules in dependency order and routes guilds to clusters by Discord snowflake.
- **Sharded runtime.** Each cluster sends a heartbeat with its guild count, active players, heap usage and memory level. The health endpoint combines those reports for the public status page.
- **Data.** MariaDB holds 1.4M+ rows across playlists, premium, per-server settings and Last.fm scrobbling. Miko has played 3.8M+ tracks.

<details>
<summary><b>Example: the search normalizer</b> (Lavalink load responses in, typed results out)</summary>

```js
/** Reject load errors; discard malformed entries without manufacturing unplayable tracks. */
export function normalizeSearch(raw, options) {
  if (!record(raw)) throw new Error("Invalid Lavalink load response.");
  const type = String(raw.loadType ?? "empty").toLowerCase();
  const data = raw.data;
  if (type === "error" || type === "load_failed") {
    const message = record(data) && typeof data.message === "string" ? data.message : "Lavalink track loading failed.";
    throw new Error(message.slice(0, 300));
  }
  if (type === "playlist" && record(data)) {
    return {
      type: MikoSearchResultType.PLAYLIST,
      playlistName: record(data.info) && typeof data.info.name === "string" ? data.info.name : undefined,
      tracks: (Array.isArray(data.tracks) ? data.tracks : []).filter(track).map(v => createMikoTrack(v, options.requester)),
    };
  }
  if (type === "track" && track(data))
    return { type: MikoSearchResultType.TRACK, tracks: [createMikoTrack(data, options.requester)] };
  return { type: MikoSearchResultType.SEARCH, tracks: type === "search" && Array.isArray(data) ? data.filter(track).map(v => createMikoTrack(v, options.requester)) : [] };
}
```

</details>

### ⚔️ World of Warcraft addons · Lua

**10 addons published on CurseForge, 10K+ downloads.** [Keystone Monitor](https://github.com/Korivash/KeystoneMonitor) is the flagship (Mythic+ keys for the whole party). The rest target **WoW Forever**: Dungeon Ledger, Legacy Tracker, AltoLite, Aggro Watch, Bindsafe, Ding Dash, Forever Party Board, Forever Haggle and Trade Bouncer (an RMT spam filter for trade chat). Guides at [korivash.com/addons](https://korivash.com/addons/).

- **Built against the real API.** A sparse clone of Blizzard's UI source for the Forever branch is the reference. A custom checker validates every `C_` namespace call in my addons against the Forever API docs before a build ships, next to a luacheck pass.
- **Release pipeline.** One script packages the zip (TOC per flavor, license, changelog), uploads it through the CurseForge API with the right game versions, then a Discord bot posts the release notes. A download monitor polls every 15 minutes and feeds the card above.

<a name="miko-rhythm"></a>

### 🎮 Miko Rhythm · four-lane rhythm game on Steam

<a href="https://store.steampowered.com/app/5450190/"><img src="assets/miko-rhythm-gameplay.webp" width="42%" align="right" alt="Miko Rhythm 1.1 gameplay: the new 3D Miko dancing on her podium beside the neon note highway mid-combo" /></a>

**Electron + Three.js, 59 songs, 236 charts, version 1.1.** [**On Steam**](https://store.steampowered.com/app/5450190/)

- **Charts from audio.** Beat tracking turns each song into four difficulty charts. A timing gate rejects any chart whose notes drift more than 15 ms off the beat grid.
- **Miko on stage.** KittyVenom's 3D Miko dances on her podium beside the highway, in 13 outfits you unlock by playing.
- **Feel.** Audio latency calibration and Auto-Sync, keyboard, controller or dance pad, Practice Mode, a Daily Challenge and a built-in chart editor.
- **Steamworks.** 40 achievements and Cloud saves. Every build gets headless render checks before it goes to the Steam beta branch.

<br clear="right" />

### 🛰️ Korivash Station · AI agent crew

Claude plans, reviews and deploys. Codex builds and reviews. Gemini handles research and art. Each agent has a `soul.md` (who it is), `memory.md` (what it learned), `task.md` (what it is doing) and `permissions.md` (what it may touch).

I talk to the crew from my phone through a Discord relay. In my private web hub, each agent walks through a pixel-art town to the building for its current job. [Public agent console](https://github.com/Korivash/agent-console-public)

### 🧰 More

| | Project | Notes |
|---|---|---|
| 🗺️ | **RouteTimecard** | Route and timecard app for lawn-care crews: route days, pay periods, invoices, QuickBooks export, offline route mode. Node + MariaDB, 130+ test files. Private beta at [routetimecard.com](https://routetimecard.com/) |
| 🧱 | **Game server tooling** | [FiveM error logs](https://github.com/Korivash/FiveM-Error-Logs), [MySQL autobackup](https://github.com/Korivash/mySQL-Autobackup-script), [AutoGitPull](https://github.com/Korivash/AutoGitPull), Palworld DDoS monitoring and Discord bridges |

## `$ cat infra.md`

```mermaid
flowchart LR
    CF["Cloudflare<br/>DNS + TLS"] --> IIS["IIS + ARR<br/>reverse proxy"]
    IIS --> Web["Websites + APIs<br/>Node / Next.js"]
    IIS --> Hub["Agent hub<br/>owner-only"]
    subgraph VPS["One Windows Server VPS"]
        IIS
        Web
        Hub
        PM2["pm2: 40+ processes<br/>bots, APIs, watchers, crons"]
        DB[("MariaDB")]
        Agents["Agent crew<br/>Claude · Codex · Gemini"]
    end
    PM2 --> Miko["Miko Radio<br/>4 shard clusters · 24 shards"]
    Miko <--> LL["Lavalink node"]
    Web --> DB
    Miko --> DB
    Agents -->|build, test, deploy| PM2
    PM2 -->|alerts| Discord(["Discord"])
```

<details>
<summary><b>Example: how the live cards stay up when a source fails</b></summary>

```js
/** Fetch with cache fallback. Returns { data, fromCache, error } */
async function source(name, cache, fn) {
  try {
    const data = await fn();
    cache[name] = { at: new Date().toISOString(), data };
    return { data, fromCache: false };
  } catch (err) {
    const cached = cache[name]?.data;
    return { data: cached ?? null, fromCache: !!cached, error: err.message };
  }
}

// atomic swap so the web server never serves a half-written file
await fs.writeFile(tmp, svg, 'utf8');
await fs.rename(tmp, path.join(OUT, name));
```

</details>

## `$ stack`

<div align="center">

<img src="https://skillicons.dev/icons?i=ts,js,python,lua,nodejs,react,nextjs,express,threejs,electron,mysql,redis,docker,windows,cloudflare,git,github,vscode,blender&perline=10&theme=dark" alt="TypeScript, JavaScript, Python, Lua, Node.js, React, Next.js, Express, Three.js, Electron, MySQL, Redis, Docker, Windows, Cloudflare, Git, GitHub, VS Code, Blender" />

</div>

| Area | Tools |
|---|---|
| **Bots** | TypeScript, Discord.js, Lavalink v4, sharding + clusters, MariaDB, Redis |
| **Web** | Node.js, Express, Next.js, React, Stripe, IIS + ARR, Cloudflare |
| **Games** | Unreal Engine, WebGPU, Three.js, Electron, Steamworks, beat tracking, Web Audio |
| **Addons** | Lua, Blizzard UI source, luacheck, CurseForge API |
| **Ops** | Windows Server, pm2, scheduled tasks, Playwright visual checks, ffmpeg |
| **AI crew** | Claude Code, Codex, Gemini CLI, shared memory files, permission scopes |

## `$ git log --oneline --reverse`

```text
2016  first line of code: tools for my own gaming communities
2020  FiveM servers: error logging, auto-updaters, backups, Discord webhooks
2022  all-in on TypeScript + Discord.js: sharded bots, dashboards, Twitch EventSub
2023  Miko Radio launches: Lavalink voice cluster, web dashboard, 24/7 radio
2024  Miko passes 10K servers, public status page, premium tiers
2025  AI in the build loop, Miko Rhythm begins
2026  own Lavalink client, ~20K servers, 10 WoW addons, AI crew on the VPS, Miko Rhythm on Steam
```

## `$ gh stats`

<div align="center">

<img src="https://korivash.com/readme/gh-stats.svg" height="165" alt="GitHub stats" />
<img src="https://korivash.com/readme/gh-langs.svg" height="165" alt="Top languages" />

<img src="https://streak-stats.demolab.com?user=Korivash&hide_border=true&background=070a0f&ring=38bdf8&fire=2dd4bf&currStreakLabel=38bdf8&sideLabels=8b98a9&currStreakNum=e6edf3&sideNums=e6edf3&dates=566173&stroke=1b2431" alt="Contribution streak" />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Korivash/Korivash/output/github-snake-dark.svg" />
  <img src="https://raw.githubusercontent.com/Korivash/Korivash/output/github-snake.svg" alt="Contribution snake" />
</picture>

</div>

<div align="center">

<sub>I run my bots, sites and browser games on one VPS. You can help cover the bill on [Ko-fi](https://ko-fi.com/korivash) or [korivash.com/donate](https://korivash.com/donate).</sub>

</div>
