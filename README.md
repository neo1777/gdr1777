# GDR1777 — a command-driven RPG that runs inside a NotebookLM notebook

Turn any NotebookLM notebook into a role-playing game. No code, no plugins: one configuration prompt, your sources as the game world.

**Play it right now** (public arena, no setup): https://notebooklm.google.com/notebook/46610caf-126a-42da-989b-981b1866bd1d — open it and type `#GDR`.

Sherlock Holmes, the Oscar Wilde trial, Grimm tales, the Bitcoin & Lightning Network books, the Wright brothers' first flight, Gagarin's Vostok 1, the *Attention Is All You Need* paper — the sources you select become the world you play in.

## What it does

GDR1777 is a **system-prompt architecture** for NotebookLM's *Configure chat* feature. It turns the notebook chat into a Game Master that:

- **Anchors everything to the sources.** Every fact in play is cited; what's not in the sources is declared as absent, never invented.
- **Runs on an action budget.** Choices that advance the story cost actions; conversation is free. The budget is declared upfront — it's a game, not just chat.
- **Tracks state honestly.** A status bar after every paid action (scene, actions spent, facts and decisions discovered), recounted from the tracked list, never from a drifting counter.
- **Triggers Studio artifacts diegetically.** A "trial" in the story becomes a real quiz, a map becomes a mind map, two discordant witnesses become a debate Audio Overview — generation starts and the story continues; the artifact returns as a found object.
- **Weaves fair-play red herrings.** False leads are dismantlable with facts from the sources, never hide the essentials, and the true solution stays reachable within the budget.
- **Is honest about persistence.** No memory between sessions: the game emits a portable `[SALVATAGGIO GDR]` save block. Paste it into a new chat to resume — no block, no resume, and the Game Master says so instead of faking memory.

## Quick start (your own notebook)

1. Create a NotebookLM notebook and upload your sources — any documents: notes, papers, books, transcripts, specs.
2. Open **Configure chat** (the settings icon in the chat panel) → **Custom** → paste the contents of [`config/game-master.en.md`](config/game-master.en.md) (or [`config/game-master.it.md`](config/game-master.it.md) for the original Italian).
3. Optionally set response length to *Longer*.
4. Save, then type `#GDR` in the chat.

Full walkthrough with screenshots logic in [`docs/how-to-build.md`](docs/how-to-build.md). The design rationale — why a budget, why the save block, why the confidentiality header — is in [`docs/design-notes.md`](docs/design-notes.md).

## Commands

`#GDR` enter game mode · `#help` command reference · `#stato` status · `#scena <n>` jump to scene (1 action) · `#fuori`/`#dentro` step out of / back into character · `#salva` save block · `#artefatto <type>` Studio generation on demand · `#audio on/off` ambient audio at story beats · `#fine` end game (debrief + save) · `#NUOVA PARTITA` restart · `#DEFAULT` exit game mode

## The configuration is the product

There is no code in this repo — that's the point. The whole system lives in a single custom-instructions prompt (~7k characters) plus optional service sources (a manual, a scene-dossier template, demo transcripts). The prompt is heavily commented in the `config/` files so you can adapt every rule: the budget formula, the status bar, the artifact repertoire, the tone.

The original language is Italian (the Game Master greets in Italian and plays in any language on request); an English translation of the config is provided.

## Community

Built by [neo1777](https://github.com/neo1777). Questions, your own arenas, save blocks worth sharing: **https://t.me/+tQQIomCHWhtjNzQ0**

If you build a notebook-game with this, keep the attribution block in the final debrief (it's parametric — point it at your own community if you run one, and mention GDR1777 as the engine). That's the whole license ask: share alike, credit the pattern.

## Roadmap

- **Game-master automation**: an isolated agent (MCP gateway with a single-notebook allowlist + Telegram bot) that collects voluntarily shared save blocks from the community and turns them into match reports, podcasts and leaderboards. In design — the privacy constraint (visitor chats on public notebooks are per-user private, invisible to everyone including the owner) is the architecture, not a bug.

## License

[CC BY-SA 4.0](LICENSE) — share, adapt, attribute, share alike. Same license family as the open books used in the public arena.
