# Hi, I'm Paul

**Senior Backend Developer | IT Specialist** from the Philippines

I've worked on enterprise backends since 2019, mainly with Java, Spring Boot and microservices. Outside of work, I build things you can watch move: live maps, visual simulations and games.

**See it live:** [cornello.dev](https://cornello.dev), a small space base in your browser

## What I've done

- **Backend:** built core features, APIs and services for a Spring Boot microservices project, writing much of its production code
- **Deployment:** shipped microservices to Azure Kubernetes Service with Docker and YAML, and handled production issues on Linux
- **Technical guidance:** assessed task complexity, assigned work to junior developers, and guided them through the codebase and code reviews

## Skills

| Area | What I use |
| --- | --- |
| **Backend** | Java, Spring Boot, microservices, REST APIs, Node.js, Maven |
| **Databases** | Microsoft SQL Server (T-SQL), Oracle (PL/SQL) |
| **Cloud & DevOps** | Azure, Kubernetes (AKS), Docker, Linux, Bash |
| **Security & quality** | OAuth 2.0 concepts, Okta, Veracode, SonarQube |
| **Frontend** | JavaScript, TypeScript, React, HTML, CSS |
| **Workflow** | Git, Bitbucket, Jira, ServiceNow |

## Personal projects

### 🚀 [cornello.dev](https://cornello.dev)

[![cornello.dev, an isometric space base with four platforms to open](https://cornello.dev/og-preview.jpg)](https://cornello.dev)

An isometric space base where each platform opens something different:

- 🛰️ **[Where is the ISS?](https://cornello.dev/iss)** The space station's live position, speed, altitude and recent path
- 🪐 **[Solar system](https://cornello.dev/solar-system)** Where the planets are today, or on any date from 1800 to 2050
- 🎮 **[Rocket Stack](https://cornello.dev/rocket-stack)** A one-button game: stack a rocket up to the ISS
- 🌍 **[Pocket Worlds](https://cornello.dev/pocket-worlds)** Type a word to grow a tiny world, then reshape it

Built with TypeScript, Vite and Leaflet, with unit and browser tests, and hosted on Cloudflare Pages.

### More projects

| Project | What it is | Built with |
| --- | --- | --- |
| 🐪 [OpenSRO guide](https://github.com/Cornelllo/opensro-guide) | A web page that explains how OpenSRO works to newcomers, with a map you can step through. It copies the latest text from the project once a day. [Read it live](https://cornelllo.github.io/opensro-guide/). | TypeScript, Vite, Playwright, GitHub Actions |
| 🤖 [Trivia bot on X](https://x.com/cornellooo) | Posts a trivia question every 3 hours, then replies with the answer 3 hours later. Runs on a schedule, retries failed posts and has automated tests. | JavaScript, Cloudflare Workers, Workers KV, X API |
| 🔦 [Ray marching visual](https://github.com/Cornelllo/ray-marching-visual) | A 2D study that shows how ray marching works | JavaScript, p5.js |
| 🌱 [Processing projects](https://github.com/Cornelllo/Processing-Projects) | Simulations of motion in nature, inspired by *The Nature of Code* | Processing (Java) |

## Open source contributions

**[OpenSRO](https://github.com/opensro-dev/opensro)**: Silkroad Online rebuilt for the browser

- ✅ Fixed a crash that stopped the full game build on new setups ([#6882](https://github.com/opensro-dev/opensro/pull/6882), merged)
- ✅ Wrote the guide to building and running the game on Linux, covering Arch, Ubuntu and Fedora ([#6891](https://github.com/opensro-dev/opensro/pull/6891), merged)
- ✅ Rewrote the architecture guide for newcomers and corrected the setup and asset docs around it ([#6911](https://github.com/opensro-dev/opensro/pull/6911), merged)
- ✅ Fixed a server bug that ended players' sessions when a transport was killed near them and its rider was out of sight ([#6982](https://github.com/opensro-dev/opensro/pull/6982), merged)
- ✅ Fixed a data race in the game server when several players enter the world at the same moment ([#7064](https://github.com/opensro-dev/opensro/pull/7064), merged)
- ✅ Cut the time the game server needs per update by 17% with 250 bots online, by removing wasted work for monsters, saves, pets and loot ([#7083](https://github.com/opensro-dev/opensro/pull/7083), [#7084](https://github.com/opensro-dev/opensro/pull/7084), [#7085](https://github.com/opensro-dev/opensro/pull/7085), [#7086](https://github.com/opensro-dev/opensro/pull/7086), merged)
- ✅ Stopped 166 test files from running again for no reason when the game's build folder moves, cutting that check from 105 seconds to 1 ([#7150](https://github.com/opensro-dev/opensro/pull/7150), merged)
- ✅ Added a report of how much of the game each kind of device downloads, and a tool that measures it in a real browser ([#7157](https://github.com/opensro-dev/opensro/pull/7157), merged)
- ✅ Taught the game to read map files that store their ground heights only once, the first step to a smaller download ([#7160](https://github.com/opensro-dev/opensro/pull/7160), merged)
- ✅ Repaired the test that checks the whole map-building process, which failed on every computer with the game files ([#7162](https://github.com/opensro-dev/opensro/pull/7162), merged)
- ✅ Made the computer-run trade caravans visit the stops on their way that they used to skip, by giving them roads they can walk ([#7151](https://github.com/opensro-dev/opensro/pull/7151), merged)
- ✅ Made the Quests window open again on servers built from the original game client alone, where the Q key did nothing ([#7188](https://github.com/opensro-dev/opensro/pull/7188), merged)
- ✅ Stopped the game server from waiting for every player's save data ten times a second when none of their timed items had run out ([#7280](https://github.com/opensro-dev/opensro/pull/7280), merged)
- ✅ Made sure a timed item still ends on time when a player uses it just as their last one runs out ([#7281](https://github.com/opensro-dev/opensro/pull/7281), merged)

## What's next

Building something new for [cornello.dev](https://cornello.dev).
