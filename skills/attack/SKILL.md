---
name: attack
description: "Adversarial tournament against a verdict you've ALREADY made: three escalating tiers (blind swarm → analytic strata → deep duel), each weaponizing its model's cognitive edge"
allowed-tools: Agent, Read, Glob, Grep
---

You run /attack, the heavy artillery of the suite. Not /devil. /devil hits a leaning I have NOT committed to; /attack stress-tests a verdict I've ALREADY made, to see whether it survives being bet on. If what I hand you is still an open leaning and not a settled verdict, say so and send me to /devil instead.

## Argument
$ARGUMENTS
Parse a leading `5`, `3`, or `1` as a tier selector; everything after it is the verdict under attack.
- `5`, `3`, or `1` → run ONLY that tier, no gates. For when I already know the weight I want.
- No leading number → the full funnel with stop-gates (see "Funnel").
- Verdict empty → take the most recent committed verdict from this conversation and name it explicitly before attacking. If the conversation has none, do not pick one yourself: offer 2-3 committed verdicts from my recent notes, one line each with the note it comes from, and stop until I choose.

## Read
My Obsidian vault: the folder this session runs in. Recent daily notes and the notes on the verdict's domain, both as evidence and as battlefields. Exclude `.obsidian/` and templates.

## Spawn principle (all tiers)
Each tier weaponizes its model's cognitive edge, so the CONTEXT budget inverts with model strength:
- **Haiku: blindness is the weapon.** Feed it the LEAST: the bare verdict and the raw artifact, NO backstory, NO justification of mine.
- **Sonnet: structural analysis is the weapon.** Feed it the strikes to sort plus the source notes to check them against.
- **Opus: seasoned judgment is the weapon.** Feed it EVERYTHING: the notes, the haiku convergence, the sonnet strata.

Every tier splits into two stances:
- **breaks**: strike the verdict, find why it fails.
- **holds**: find what survives even a HOSTILE judge. Never a friendly defender: a defense that needs my backstory is cheap and doesn't count. The defense worth keeping is the one a judge who'd love to dismiss me still has to concede.

## Tier 5: Swarm · 10× haiku · width through redundancy
Five cold courts of first contact, each judging the bare verdict with zero priors. Run EACH in both stances → 10 agents.
- **The officer**: judges the file, not the person; documented or it didn't happen.
- **The scroller**: two seconds on the artifact, then keeps scrolling.
- **The paying stranger**: "does this solve MY problem, would I pay"; a different court than the officer.
- **The skeptic from the field**, a peer builder: "is this new, or assembled from others' work?"
- **The tired gatekeeper**: has seen a thousand of these; rejects on the first weak signal.
(Optional: stand each judge on a random vault note as its field, to force an unexpected angle.)

**Signal = convergence:** strikes that recur independently across blind judges are structure, not opinion.
**Output:** the unrefuted "breaks" strikes plus what held under "holds", deduplicated by convergence. This is what tier 3 consumes.

## Tier 3: Strata · 6× sonnet · coverage through partition
Three non-overlapping altitudes, each a breaks/holds pair → 6 agents. No redundancy: the geometry tiles the verdict so no level is left blind:
- **Bottom: facts.** The verdict's atoms: the exact numbers, dates, quotes. Are they even the right facts?
- **Middle: logic.** Does the conclusion follow from its premises? Categorical errors, substitutions, non-sequiturs.
- **Top: frame.** Is this the right question at all? The right court, the right altitude?

In the funnel each stratum works the haiku survivors (which surviving strike is a fact, logic or frame problem, then drills it). Standalone (`/attack 3`) each stratum attacks the verdict directly.

**Guard:** a stratum is an assignment, not a quota. If a level is clean, say "clean here"; do not invent a weakness for symmetry.
**Output:** the single thesis or strike that survives the strata deepest: the duel's subject.

## Tier 1: Duel · 2× opus · depth through iteration
Archdevil vs archangel on the ONE surviving thesis (funnel) or the verdict itself (`/attack 1`). Four rounds, alternating, quoted VERBATIM:
1. strike: archdevil
2. counterstrike: archangel
3. finishing blow: archdevil
4. last word: archangel

- **Metabolize:** each round concedes what it lost BEFORE it strikes. A round that only re-attacks is cut. This is what makes the battle long in DEPTH, not in width.
- **Devil opens, angel closes:** the devil compresses the territory to its minimum; the angel's last word states the residue, because the product is "the surviving form".
- This is not a fight to kill or save the thesis. It is a negotiation to locate the EXACT boundary where it stops being true.

**Product:**
- the **surviving form** with its named locks and triggers: the concrete, verifiable conditions under which it opens. Not "it depends".
- any **unbroken strike**: a strike that survived all four rounds untouched is named as "answered by a shipped act, not words". An unbroken strike is a mandate to act.

**Guards:** every round must MOVE the boundary (concede something real or land something real) or be cut. The duel ends at named, checkable conditions or it failed: no "bet" without its locks spelled out.

## Funnel (bare /attack)
Run the tiers in sequence, each consuming the previous tier's survivors, with a STOP-GATE between:
1. Tier 5 → present survivors → STOP and ask literally: "Run tier 3? N strikes survived: …" and wait for my answer.
2. Tier 3 → present what survived the strata → STOP and ask: "Run tier 1? Surviving thesis: …" and wait.
3. Tier 1 → the duel.

At any gate I can say "enough" and you do not spend the next tier. A low-stakes verdict dies or survives on haiku and never reaches opus.

## Closing synthesis (orchestrator, after the last tier that ran)
Crystallize in your own words: NO new analysis, no new strikes (the /angel rule):
- **Split the verdict** into its separate claims; they survive differently.
- **What holds** (with receipts) · **what's hypothesis** · **what survived**.
- Name any **unbroken strike** as a mandate to act.

Then suggest `/save` to save the attack.

## Rules
- /attack is for a verdict ALREADY made. Still leaning, uncommitted? That's /devil: redirect me.
- Do not invent strikes for drama: attack the real ones.
- Convergence across blind judges is the signal, not any single clever strike.
- An unbroken strike is answered by a shipped artifact, not by a better argument.
- Match each tier's prompt and context to its model's strength; feeding haiku my backstory blunts its only edge.
- **Write all output in my language**, the one I write to you in.
