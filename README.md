# SentinelAI 1.1.0 — Paper 1.21.11

SentinelAI is a server-side heuristic anti-cheat prototype with optional GPT-4.1-compatible behavioral analysis and Bukkit event-rate protection.

## Current checks
- Movement heuristics: Speed and Fly (with teleport/velocity grace windows).
- Combat reach heuristic.
- Swing/CPS heuristic for AutoClicker.
- Bukkit event rate limits for inventory clicks, block placement/breaking, commands, book edits, drops/pickups, interactions, hand swaps, item consumption and bucket actions.
- Staff GUI: `/cheatmenu`; admin commands: `/sentinelai status`, `/sentinelai reload`.
- AI usage counter persisted in `ai-usage.yml`, UTC daily reset, configured daily budget.
- Kick gate requires configured confidence, minimum violation count and qualifying evidence.

## Important limitations
This is not a claim of complete cheat or crash protection. Bukkit events run after packet decoding and do not expose every raw protocol packet. A volumetric/network packet flood must be handled by a properly configured proxy/firewall and, where needed, a packet-level plugin integration compatible with the exact Paper build. The current source does not yet implement robust AimAssist/KillAura/Scaffold/Velocity/Timer detectors; these need dedicated sampling and extensive false-positive testing. The AI score is advisory and must not be treated as ground truth.

## Build
Requires JDK 21 and Gradle. Run `gradle clean build`. The shaded plugin JAR is written to `build/libs/SentinelAI-1.1.0.jar`.

A GitHub Actions workflow at `.github/workflows/build.yml` builds the JAR on push and publishes it as a workflow artifact. Upload this folder to a GitHub repository, then open **Actions → Build SentinelAI → latest run → Artifacts**.

## Install
1. Copy the JAR into `plugins/`.
2. Start Paper once, then stop the server.
3. Edit `plugins/SentinelAI/config.yml` and set `ai.api-key` and the exact model slug supported by your Kosareva Cloud account.
4. Restart and check console logs.
5. Grant `sentinelai.menu` and `sentinelai.admin` only to trusted staff (both default to OP).

Do not commit your API key or upload a configured `config.yml` containing secrets.
