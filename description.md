# Boardgame Design Hydra — Design Notes

## The short version

Hydra is a routed design system rather than a single prompt. It exists
because "help me design a board game" is really a dozen different jobs
wearing one hat, and a skill that tries to answer all of them in one
undifferentiated pass tends to either drown a simple idea in unwanted
process or skip the process a complicated one actually needs. So this is a 
skill which helps/.

## The problem

Board game design has a recurring failure mode: we have enthusiasm, is
produces a theme and a vibe, but the turn structure, the win condition, 
and the component list stay vague until far too late in the process to fix
cheaply. A general-purpose creative assistant will happily riff on theme
forever without ever forcing the boring structural questions. Hydra's job
is to force them early, and to force them the same way every time so the
designer isn't relitigating first principles on every project.

## The approach

Three design choices carry the rest of the system:

**Routing before generation.** `SKILL.md` classifies the request before
doing any design work. This keeps a simple genre question from triggering
the full Ideas Go pipeline, and stops a full pipeline request from being
answered with a narrow genre note. The routing table is the single
decision point; everything downstream assumes it was correct.

**Hard gates before detail.** Nothing gets a components list or a
mechanics pass until it has a turn structure, a primary verb set, a win
or loss condition, and a minimal component model, even if all four are
rough. This is a deliberate ordering choice: it's cheaper to argue about
a paragraph-long core loop than to unpick a fully detailed prototype that
turns out not to have one.

**A fixed arbitration hierarchy.** When design goals conflict, and they
always do, the referee resolves them in a set order: intent, then
friction, then balance, then core loop integrity, then component economy,
then randomness, then interaction, then market fit. This is intentionally
not configurable per project. The value of a fixed hierarchy is that
trade-offs get resolved consistently rather than by whichever
consideration happens to be loudest in that conversation.

## Architecture

`SKILL.md` holds the router, the Ideas Go pipeline, the referee's lens
priority table, and the operating rules (cap of one to two new mechanics
per iteration, always keep the build playable, never invent playtest
results). Everything else is progressive disclosure: nine reference files
covering genres, eurogame theory, utility engines, mechanic invention, the
referee's full rules, the playtest system, personas, the control plane,
and house writing style, read only when the router sends the session
there. Ten templates fix the output shape for prototype packs, rules
drafts, playtest plans and reports, the dashboard, decision logs, and the
authoritative build format. One JSON schema, `design_brief_v1`, defines
the structured brief that the wizard produces and the autopilot runner
consumes.

## Data or control flow

A typical Ideas Go run: intake (up to eight questions, defaults filling
anything skipped) produces a `design_brief_v1` object > the object is
checked against the four hard gates > if it passes, the pipeline generates
a core loop, win condition, component list, rules v0.1, and playtest plan
> any competing design pressures in that output are arbitrated through the
referee's lens hierarchy > the result is written out using
`templates/ideas_go_output.md`, with accepted decisions, rejected
decisions and reasons, and unresolved questions reframed as playtest
hypotheses.

## Design decisions

**Eurogame theory got its own file instead of living inside the genre
list.** Eurogame design carries enough distinct baggage (German market
history, awards culture, community and diffusion patterns, the specific
pleasures the genre optimises for) that folding it into the general
`genres.md` table would have buried it under seventeen other entries that
don't need that depth. The trade-off is a small amount of duplication in
the routing table, which was judged worth it.

**Personas are fixed and hand-written, not generated per session.**
Generating fresh personas on demand would scale better, but it would also
mean losing consistency across projects: the value of "Sol always plays a
calm, fair referee" comes from Sol staying Sol between sessions. Fixed
personas were chosen over dynamic generation for that reason. The
rejected alternative was a persona-generation sub-routine; it wasn't
pursued because untested generated personas are a weaker signal for
playtesting than known ones.

**Kill criteria exist and are meant to be used.** The system is willing to
recommend a project be shelved after three unresolved iterations rather
than iterating indefinitely. This was a deliberate choice against
open-ended "just keep polishing" behaviour, on the view that a design
tool that never says stop isn't doing its job.

## Trust and boundaries

The skill has no execution capability of its own. It reads and writes
markdown and structures a JSON object; it does not run code, fetch data,
or hold state between sessions beyond whatever the host conversation
retains. All playtest results, feedback, and iteration history it
reasons about have to come from the user; the operating rules explicitly
forbid inventing playtest results, and the runtime-assumptions note in
`SKILL.md` says to proceed on reasonable defaults rather than block when
prior iteration data isn't present, not to fabricate that data instead.

## Current state

Working, as a Claude Skill: router, all reference files, all templates,
and the schema are complete and cross-referenced correctly against each
other. Not yet run through a formal evaluation loop (trigger-accuracy
testing, benchmarked output scoring), so quality claims beyond internal
consistency are unverified rather than measured.

## Operational notes

No deployment step. The skill is loaded by whichever Claude surface reads
skills from its configured directory, and reference files are pulled into
context only when the router's classification calls for them, which keeps
token cost proportional to what the session actually needs.

## Limitations and awkward bits

The referee's priority order is a genuine opinion about what matters most
in game design (learnability over experience over fairness over
production over novelty) and it will occasionally be wrong for a specific
project's goals. There's no per-project override, so a designer who
disagrees with the ordering has to argue it out in conversation rather
than reconfigure it. That's a live tension, not a solved one.

## Future direction

An eval set for trigger accuracy and output quality would be the natural
next step, following the loop described in `skill-creator`. A per-project
override for the lens hierarchy is plausible but hasn't been designed;
doing it without undermining the point of having a fixed hierarchy at all
is the open question.

Author: TABARC-Code
