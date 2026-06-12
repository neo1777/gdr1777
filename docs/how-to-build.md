# How to build your own notebook-game

Ten minutes, no code.

## 1. The notebook

Create a notebook in NotebookLM and upload your **game material**: any documents — meeting minutes, a thesis, a codebase's docs, family letters, a book chapter, an incident postmortem. Heterogeneous is fine; the game adapts. 3–10 substantial sources is a sweet spot to start.

## 2. The configuration

Open the chat settings (⚙ → *Configure chat* → *Custom*) and paste the full config from [`config/game-master.en.md`](../config/game-master.en.md) (English) or [`config/game-master.it.md`](../config/game-master.it.md) (Italian original).

Before pasting, edit one thing: the `[COMMUNITY-LINK]` placeholder in rule 6 — your group's link, or keep the GDR1777 community. Optionally set response length to *Longer*. Save.

## 3. First match

Type `#GDR`. The Conductor shows the welcome screen: pick **B** (build from my material) for the fastest start — it explores your sources, declares what it found, proposes an arc. Or **D** for a branching gamebook.

Play. At the end (`#fine`) you get a debrief with cited facts and a save block. Copy the save block somewhere: it's your match, portable.

## 4. Optional: service sources

The system recognizes sources prefixed «GDR1777 —» as *service sources* (rules, not world). Useful ones to add:

- **A scene dossier**: a pre-built case (map of the nodes with cited leads + a scene script). Ask the chat in DEFAULT mode to «prepare a scene dossier on <topic>» and it will draft one from your material; save it back as a source titled «GDR1777 — dossier: <topic>». Next match: option A plays it directly.
- **Demo transcripts**: short example matches (imaginary settings) that teach the format by example.

## 5. Optional: going public

Share → *Anyone with the link* → viewer. Things to know, from experience:

- Visitors' chats are **private per-user**: you will never see their games. The save block they can share is the only feedback channel — build your community around it.
- You **cannot pin** which sources are pre-selected for visitors: everything starts checked. The config compensates by asking what to play on.
- Visitors can read every source with one click. Don't put real secrets in sources; the optional confidentiality module protects the play experience, not data.
- Generation limits apply per Google account — the visitor's, not yours.

## 6. Troubleshooting

- **The Conductor plays on the service sources** → check their titles start exactly with «GDR1777 —».
- **The config doesn't fit** (10,000 char limit) → drop the optional confidentiality module, or trim the welcome screen.
- **The status bar numbers drift** → they shouldn't (the config recounts from the list); if they do, `#stato` forces a recount.
- **An artifact never lands** → Studio generations take ~10 min and can fail silently; regenerate from the Studio panel.
