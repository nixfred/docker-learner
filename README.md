<p align="center"><a href="https://nixfred.com/docker-learner/"><img src="assets/readme-hero.svg" alt="Docker Learner — an eight-module path from container basics to production troubleshooting" width="100%"></a></p>

<h1 align="center">Docker Learner</h1>

<p align="center"><strong>A single-page Docker field guide with eight progressive modules and copy-ready examples.</strong></p>

<p align="center"><a href="https://nixfred.com/docker-learner/"><strong>Open the training platform</strong></a></p>

## What ships today

Docker Learner is one self-contained HTML application: no framework, dependencies, account, backend, build step, or runtime API. It presents eight modules in a sidebar, stores visited-module progress in the browser, and copies command blocks to the clipboard.

```mermaid
flowchart LR
    B[Browser] --> H[index.html]
    H --> N[Eight-module navigation]
    H --> C[Copy-ready command blocks]
    H --> P[Visited-module progress]
    P --> L[localStorage<br/>completedModules]
    C --> T[Your terminal]
    T --> D[Your Docker environment]
```

The training page explains commands; it does not execute them. Docker is only required on the separate machine or terminal where you choose to practice.

## Learning path

```mermaid
flowchart LR
    M1[1 · Setup<br/>and basics] --> M2[2 · Images]
    M2 --> M3[3 · Container<br/>management]
    M3 --> M4[4 · Data<br/>persistence]
    M4 --> M5[5 · Compose<br/>basics]
    M5 --> M6[6 · Advanced<br/>Compose]
    M6 --> M7[7 · Production<br/>patterns]
    M7 --> M8[8 · Troubleshooting]
```

| Module | Focus | Representative practice |
| ---: | --- | --- |
| 1 | Environment setup and fundamentals | Install, inspect, pull, run, stop, and remove |
| 2 | Image construction | Dockerfiles, layers, cache behavior, multi-stage builds |
| 3 | Container operations | Ports, environment variables, limits, logs, and inspection |
| 4 | Persistent data | Named volumes, bind mounts, backup, and restore |
| 5 | Compose fundamentals | Services, dependencies, multi-container application stacks |
| 6 | Advanced Compose | Custom networks, discovery, scaling, health checks, and secrets |
| 7 | Production patterns | Non-root images, scanning, optimized builds, logging, monitoring |
| 8 | Troubleshooting | Failed starts, networking, storage pressure, builds, daemon debugging |

The examples include Node.js, Go, React, Nginx, PostgreSQL, Redis, Elasticsearch, Prometheus, and other common infrastructure components. They are instructional fragments, not checked-in runnable sample projects.

## Container mental model

```mermaid
flowchart TD
    D[Dockerfile + build context] -->|docker build| I[Immutable image layers]
    R[Registry] -->|docker pull| I
    I -->|docker run| C[Container process]
    C --> N[Network + published ports]
    C --> V[Volume or bind mount]
    C --> E[Runtime configuration]
    C --> O[Logs + metrics + inspect]
```

The curriculum moves from the image/container distinction into the boundaries that matter in real deployments: configuration, networking, persistence, resource controls, security, observability, and recovery.

## Practice loop

Each module is designed for a two-window workflow: read and copy in the browser, execute in a terminal, inspect the result, and clean up deliberately.

```mermaid
flowchart LR
    L[Read the concept] --> C[Copy a command]
    C --> R[Run it locally]
    R --> O[Observe output and state]
    O --> Q{Expected result?}
    Q -->|yes| N[Move to next example]
    Q -->|no| D[Inspect logs / status / config]
    D --> R
    N --> X[Clean up resources]
```

> [!CAUTION]
> Examples are real shell commands. Read them before execution, substitute your own paths and secrets, and pay special attention to prune, remove, kill, volume, and system-level commands. Use an isolated practice machine when possible.

## Run the platform

### Directly

```bash
git clone https://github.com/nixfred/docker-learner.git
cd docker-learner
xdg-open index.html   # Linux
open index.html       # macOS
```

### Through a local server

```bash
python3 -m http.server 8000
```

Open `http://localhost:8000`. The hosted version is published from `main` through GitHub Pages at [`nixfred.com/docker-learner/`](https://nixfred.com/docker-learner/).

## Interaction reference

- Click a module to display it and mark it visited.
- Click **Copy** on a command block to send its text to the Clipboard API.
- Press `Alt+1` through `Alt+8` to open a module directly.
- Progress is `visited modules ÷ 8`; it does not validate whether commands were executed successfully.
- Progress is stored under the `completedModules` localStorage key for the current origin.

The current implementation does **not** include theme switching, full-text search, import/export, achievements, lesson locks, command favorites, exercises, or execution verification. Some wiki pages describe those broader product ideas; use the application itself and this README as the source of truth for shipped behavior.

## Architecture

```text
.
├── index.html                  # Complete curriculum, styling, and interactions
├── assets/readme-hero.svg      # README title artwork
├── wiki/                       # Extended curriculum and historical product docs
├── docker-learner-prompt.md    # Original generation brief
├── CLAUDE.md                   # Maintainer guidance
├── LICENSE                     # MIT license
└── README.md
```

All CSS and JavaScript are inline in `index.html`. There are no external page assets or third-party scripts, so the training interface can run offline after the repository is available locally.

## Validate changes

Static checks can catch markup and JavaScript syntax problems:

```bash
# Serve and open the app
python3 -m http.server 8000

# Then verify all eight modules, copy buttons,
# Alt+1…Alt+8 navigation, responsive layout,
# and localStorage persistence in a browser.
```

Because clipboard access depends on browser permissions and context, test it through `localhost` or HTTPS as well as through a directly opened file.

## Documentation note

The checked-in wiki is useful for topic depth, but several interaction claims exceed the current implementation. Links inside those files also retain the original `yourusername` placeholder. Until those documents are reconciled, prefer this README for installation and feature truth, and inspect `index.html` for exact behavior.

## License

[MIT](LICENSE) © 2025 Pi.

---

<p align="center"><strong>Learn the model. Run the command. Inspect the boundary.</strong></p>
