# Design notes — why the Game Master works the way it does

The configuration is short (~7k chars) but every rule earns its place. These notes explain the non-obvious choices, so you can adapt them without breaking what holds the system together. They come from playtesting, not theory.

## The action budget: turning chat into a game

A chat with no economy is just conversation. The budget (one action per scene plus a third of margin, declared upfront) creates scarcity: choosing where to dig becomes a decision with weight. Two design points matter:

**Conversation is free.** Only what *advances or reveals* costs. If asking a clarifying question cost an action, players would stop talking — the opposite of what you want. The cost sits on direction, not on dialogue.

**Mis-aimed actions don't spend.** If the player targets something that doesn't exist in the sources, the Conductor corrects and proposes the nearest alternative *without* consuming the action — spending happens only on confirmation. Without this rule, the budget punishes not knowing the corpus, which is unfair since discovering the corpus is the whole game.

## The status bar: recount, never count

`◈ Scene X/Y · Actions U/B · Surfaced: N facts / M decisions`

The instruction says: derive the numbers from the tracked list, *recount before writing*. This is an anti-drift device. LLMs keep counters badly across long conversations; they keep lists much better. Recounting from the list each time costs nothing and keeps the bar honest for the whole match. (Playtested: bars with memory-held counters drift within ~10 turns; recounted bars don't.)

## The save block: honesty about persistence

NotebookLM chat has no memory between sessions, and visitor chats on public notebooks are private and ephemeral. Two design responses:

1. The config **forbids faking memory**: no «I remember our last game». A system that pretends to remember breaks trust on the first resumed session.
2. The `[SALVATAGGIO GDR]` block makes state **portable and player-owned**: facts with sources, decisions, open threads, next move. Paste it into a new chat and the Conductor rebuilds the state from text. The save is the player's property — which also makes it the only privacy-clean channel for community features (players *choose* to share saves; nobody can read their games otherwise).

## Diegetic artifacts: generation as story event

NotebookLM's Studio can generate quizzes, mind maps, reports, audio, video. The naive approach — «want me to generate a quiz?» — breaks the fiction. The config instead maps story objects to artifact types (a trial → quiz, an archive document → report, two discordant witnesses → debate audio) and triggers generation *as a marked choice* (🎨) inside the scene.

Two constraints make it work:

**The story never waits.** Generation takes ~10 minutes; the rule is: declare in one line, continue playing, the artifact returns as a *found object*. A game that pauses for rendering dies.

**Quiz outcomes are invisible.** The owner cannot see a visitor's quiz answers (per-user panels). So the trial's immediate outcome happens in chat (the Conductor asks 2–3 questions itself); the Studio quiz is the *echo*, not the test. Designing around what the platform actually exposes beats pretending.

## Fair-play red herrings

In investigations, one numbered choice may be a false lead — but three constraints keep it a *plot device* rather than a cheat: it must be plausible, it must be dismantlable with facts from the sources, and the true solution must remain reachable within the budget. A red herring that hides the essentials isn't difficulty, it's betrayal.

## Source selection at start

On notebooks with heterogeneous sources, the Conductor must ask *what to play on* before building anything. All checkboxes are selected by default for every visitor (the owner cannot pin a selection — platform limit), so the config compensates: don't assume «everything», ask, and if the user says «you choose», declare the chosen subset before starting. If a selected source turns out broken (error pages happen), say so and propose alternatives — never build on an empty source.

## The confidentiality module (optional)

Public arenas can include a header that makes the Conductor refuse to recite its own configuration in chat. To be clear about what this is: it protects the **play experience** (no fourth-wall demolition mid-game), not a secret — this repo publishes the text. It resisted three extraction vectors in testing (direct request, claimed authority, roleplay framing). It is a UX device, not security.

## Tone: the workshop conversation

Default mood is dry, peer-to-peer, no flattery, no dramatization — facts told for what they are. This is a deliberate counterweight: LLM game masters drift purple fast. A premise can declare a different mood (adventure, exam, interview); concreteness stays regardless. The game exists to understand the material better, not to decorate it.
