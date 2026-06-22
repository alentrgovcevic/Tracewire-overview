# TRACEWIRE 🟢

*A territory-carving auto-battler — Xonix's geometry meets Vampire Survivors' build chaos.*

You're a repair nanite on an infected motherboard. Carve a loop and everything trapped inside dies — but claimed territory earns nothing, so all your income lives in dangerous space.

![engine](https://img.shields.io/badge/engine-Unity%206.3%20LTS-black)
![lang](https://img.shields.io/badge/language-C%23-purple)
![tests](https://img.shields.io/badge/core-xUnit%20tested-success)
![status](https://img.shields.io/badge/status-M0%20prototype-orange)

## Why it's interesting (engineering-wise)
The game logic is built as an **engine-independent, pure-C# simulation core** that knows nothing about Unity. Unity consumes it as source; the core is tested **headlessly** with `dotnet test`. This keeps the fun-critical logic fast to iterate, deterministic, and unit-testable — and would make porting to another engine or platform straightforward.

```mermaid
flowchart LR
  subgraph Core["TracewireCore · pure C#"]
    GRID["Grid + trail"] --> FILL["Flood-fill capture"]
    FILL --> SIM["Deterministic simulation step"]
  end
  TESTS["TracewireCore.Tests · xUnit"] -->|dotnet test, headless| Core
  Core -->|consumed as source| UNITY["Unity 6 project"]
  TOOLS["tools/sync-unity.sh"] -->|one-way sync| UNITY
```

## Principles
- **Behavior in code, parameters in data** — tunable balance without recompiles.
- **Simulation core has zero engine dependencies** — Unity is a renderer/input shell over a testable core.
- **Disciplined scope** — explicit kill criterion: if carving-into-hordes isn't fun by ~6 weeks, stop. (Building the right thing, not just building.)

## Stack & target
Unity 6.3 LTS · C# · xUnit · targeting **Steam first**, iOS second.

## Layout
| Path | Contents |
|---|---|
| `core/TracewireCore/` | Pure C# simulation (grid, trail, flood-fill capture) |
| `core/TracewireCore.Tests/` | xUnit tests (`dotnet test`) |
| `unity-src/Game/` | Unity-side scripts (source of truth, synced in) |
| `docs/` | Game design, tech plan, market research, level design |

## Media
_Add gameplay GIFs/screenshots to `docs/screenshots/`._

---
© 2026 Alen Trgovcevic. Source code is private; this repository is a public design & architecture overview.
