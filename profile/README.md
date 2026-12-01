## Hello, traveller! :wave:

Welcome to Sunny's organization on GitHub.

Sunny is a microservices-based osu! Discord bot ecosystem with integrated web services. The services communicate via shared database, Redis cache/pub-sub, and RESTful APIs.

:information_source: You may want to join our [Discord server](https://discord.gg/ufHV3T3UPD).

## Service Architecture

```mermaid
flowchart TB
    subgraph External["External Clients"]
        discord(["Discord Users"])
        webbrowser(["Web Browser"])
    end

    subgraph Public["Public-Facing Services"]
        bot["bot<br/>(Python/discord.py)"]
        website["website<br/>(Vue.js) :3000"]
    end

    subgraph Internal["Internal Services"]
        api["api<br/>(Python/FastAPI) :3001"]
        lavalink["lavalink<br/>(Java/Lavalink) :2333"]
    end

    subgraph Data["Data Stores"]
        mongo[("MongoDB<br/>Primary Database")]
        redis[("Redis<br/>Cache & Pub/Sub")]
    end

    subgraph Init["Initialization"]
        mongoseed["mongo-seed<br/>(Setup Script)"]
    end

    subgraph ExternalAPIs["External APIs"]
        osuapi["osu! API v1/v2"]
        youtube["YouTube/Music Sources"]
        soundcloud["SoundCloud"]
        bandcamp["Bandcamp"]
    end

    %% Client connections
    discord --> bot
    webbrowser --> website

    %% Service-to-service HTTP
    bot -->|"audio streaming"| lavalink
    website -->|"command list"| api
    website -->|"bot stats"| api
    api -->|"OAuth callbacks"| website

    %% External APIs
    bot -->|"beatmaps & users"| osuapi
    lavalink --> youtube
    lavalink --> soundcloud
    lavalink --> bandcamp

    %% Data store connections
    bot --> mongo
    api -->|"saves OAuth tokens"| mongo
    bot -->|"writes stats/commands"| redis
    api -->|"reads stats/commands"| redis
    mongoseed -->|"initializes"| mongo

    %% Styling
    classDef client fill:#e1f5fe,stroke:#01579b,color:#01579b
    classDef public fill:#e8f5e9,stroke:#2e7d32,color:#1b5e20
    classDef internal fill:#f3e5f5,stroke:#7b1fa2,color:#4a148c
    classDef data fill:#fce4ec,stroke:#c2185b,color:#880e4f
    classDef external fill:#eceff1,stroke:#546e7a,color:#37474f
    classDef init fill:#fff8e1,stroke:#f57f17,color:#f57f17

    class discord,webbrowser client
    class bot,website public
    class api,lavalink internal
    class mongo,redis data
    class osuapi,youtube,soundcloud,bandcamp external
    class mongoseed init
```

## Services

| Service        | Language          | Purpose                                           |
| -------------- | ----------------- | ------------------------------------------------- |
| **bot**        | Python/discord.py | Discord bot for moderation, osu!, and music       |
| **api**        | Python/FastAPI    | Statistics API and OAuth2 handler for website     |
| **website**    | Vue.js            | Public website for commands and stats             |
| **lavalink**   | Java/Lavalink     | Audio streaming service for music playback        |
| **mongo**      | MongoDB           | Primary database for persistent storage           |
| **redis**      | Redis             | Cache for bot stats/commands                      |
| **mongo-seed** | Node.js/Shell     | Database initialization and seeding               |

## Key Features

### Discord Bot Capabilities

**osu! Integration (27 commands):**
- Direct osu! API v1/v2 integration (no intermediate service)
- Beatmap information and difficulty calculation
- Player statistics and rankings (all 4 modes: std, taiko, ctb, mania)
- Recent score tracking and comparisons
- Top plays display per gamemode
- PP calculation and simulation (pp, whatif, ppforrank, bonus, recalcpp)
- Replay recording and rendering with customizable skins
- Recording settings (volume, dim, cursor size)
- Ranking graph generation with Redis caching (24h)
- Per-channel beatmap context for convenient commands

**Music Playback (19 commands):**
- YouTube, SoundCloud, and Bandcamp support
- Queue management and playback controls
- Audio streaming via Lavalink
- Premium audio effects (nightcore, vaporwave, lowpass, vibrato, tremolo)
- Track recommendations (premium)
- DJ role permissions
- Auto-disconnect and autoplay features
- Volume control and seeking
- Loop modes and shuffle

**Fun & Games (12 commands):**
- osudle guessing game (song and background modes)
- Coin flips, dice rolls, magic 8ball
- User duels and love calculator
- Reaction polls

**Moderation (2 commands):**
- Message pruning
- Bot message cleanup

**Image & Social (5 commands):**
- Avatar display
- Animal images
- Reaction GIFs (wink, pat, hug)

**Server Management:**
- Custom prefix configuration
- Premium server boosting
- Message listener toggles
- User data management (GDPR-compliant forgetme)

**Utility:**
- Weather forecasts with unit customization
- Bot and server information
- Comprehensive help system

### osu! API Integration

Both bot and API use the [**aiosu**](https://github.com/NiceAesth/aiosu) library for osu! API interaction:

## Infrastructure

### Deployment Architecture

Services are containerized and orchestrated via Docker Compose with two compose files:

**Main Stack (docker-compose.yml):**
```
Docker Host
├── bot (discord.py) - Main Discord bot
├── api (FastAPI) - REST API service :3001
├── website (Vue.js) - Frontend :3000
├── mongo (MongoDB) - Primary database
├── redis (Redis) - Cache and pub/sub
└── mongo-seed (initialization) - Database seeding
```

**Audio Stack (docker-compose.lavalink.yml):**
```
Docker Host
└── lavalink (Java/Lavalink) - Audio streaming :2333
```

## Code Style

| Language       | Standards                                              |
| -------------- | ------------------------------------------------------ |
| **Python**     | Python 3.9+, type hints, Black formatter, isort        |
| **TypeScript** | ESLint, Prettier, Vue 3 Composition API                |
| **C#**         | .NET 6+, async/await, standard C# conventions          |

## License

Copyright (c) 2023 NiceAesth, Sunny Bot Developers. Source available, all rights reserved.

See individual repository LICENSE files for complete terms.
