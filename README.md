# AI Leaderboard Roundup

One page that collects the major AI model leaderboards: one tab per source, one card per ranking, and a cross-board podium.

**[Open the page](https://btaira.github.io/ai-leaderboard-roundup/)** · one `index.html`, no build step, no dependencies beyond Google Fonts.

The same page is published as a [Claude artifact](https://claude.ai/artifact/UPT4zoSGdYGj8SZqZBJmXc).

## Sources

| Source | What it ranks |
|---|---|
| [Artificial Analysis](https://artificialanalysis.ai/leaderboards/models) | Benchmarks, cost, speed |
| [Oossa](https://oossa.com/en/models) | LiveBench categories |
| [Scale Labs (SEAL)](https://labs.scale.com/leaderboard) | Expert-designed benchmarks |
| [ARC Prize](https://arcprize.org/leaderboard) | ARC-AGI puzzles and games |
| [Epoch AI](https://epoch.ai/benchmarks) | Combined capability index and hard math |
| [SemiAnalysis GDPx](https://gdpx.semianalysis.com/) | Agentic work across 11 professional domains |
| [LMArena](https://arena.ai/leaderboard/text) | Human preference votes |
| [OpenRouter](https://openrouter.ai/rankings) | Usage: tokens and requests, not quality |

Figures are dated snapshots, not live data. Each card carries its own date and a confidence rating, and says so when a figure was carried over from an earlier week.

## Versions

The box at the top of the page shows the version, the snapshot date, how many rankings are under 80% confidence, and the next refresh. Only the version is typed by hand; the rest is computed from the data.

- **Minor (v1.0 → v1.1):** a data refresh, a fix, or a small change.
- **Major (v1.x → v2.0):** a redesign, or a source added or removed.

The [commit history](https://github.com/btaira/ai-leaderboard-roundup/commits/main/) is the changelog: one commit per version, titled `v1.1: what changed`.

## Updating

Every update goes to both copies, in the same session:

1. Edit `index.html`. Data is the `S` array; set `RUN` to the refresh date and bump `VER`.
2. Check that the page renders with no script errors.
3. Push to `main` with a `vX.Y: summary` commit.
4. Publish the identical file to the Claude artifact.

A scheduled task does this every Sunday morning, Pacific time.
