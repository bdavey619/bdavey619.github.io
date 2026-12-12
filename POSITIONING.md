# Positioning

*What this site is for, and how to decide what belongs on it.*

Last updated: 12 December 2026

---

## The claim

> There's something interesting here that people aren't seeing.
> Can I build something that makes them see it?

That's the site. Everything on it is evidence for that one sentence.

On the page it reads as the headline:

> **I build small things that change what you notice.**

"Notice" is deliberate, not decorative. It is already the load-bearing verb
across the work — Seasonal's stated goal is *"I started noticing the year,"* The
Local Season is about noticing routines, State of the League is about which
teams are actually moving. Earlier drafts ended on "how you see a familiar one," which
was an abstraction standing in for the real thing.

Shifting perspective is the reason the projects exist. It's not a side effect of
being curious, and it's not a portfolio theme applied after the fact — it's the
actual motive. A project belongs here when it takes something a person already
encounters and makes them notice what was always in it.

## Who this is for

Someone who has just been given the link — a colleague, a recruiter, a founder,
a person who read something and looked me up. They will spend roughly ninety
seconds. They should leave able to describe what I do to someone else.

They should *not* have to click anything to get the idea. The homepage carries
the claim and the evidence together.

## What I want them to come away with

In order of priority:

1. **This person notices things other people walk past, and then builds the
   thing that makes the noticing transferable.**
2. He does this well enough, and often enough, that it's clearly a habit rather
   than a hobby.
3. He's a finance leader — which is where the instinct gets applied at scale, on
   problems with real money attached.

Note the order. The finance credential is what makes the claim *credible*, not
what makes it *interesting*. Leading with it turns the site into a résumé, and a
résumé is exactly what the work is better than.

**So it comes second, not never.** Two short paragraphs sit under the headline:

1. Who I am in one clause ("By day I lead finance at a software company"), then
   the range of what I build, named by what each thing makes visible: the season
   in your cooking, the game worth your evening, what a stock price is quietly
   assuming, the month a city is most itself.
2. How I build: things I want to come back to, that refresh on their own and
   check their own work. This is the product approach, and it is what separates
   these from one-off demos.

Keep both paragraphs true. If a project stops refreshing or stops checking
itself, the sentence has to change, not the project's label.

## What this site is not

- **Not a personal library.** The original build was organized around four
  facets of a person — projects, seasons, quotes, photos. That structure asks
  "who is Brett?" and answers with a list of interests. Wrong question.
- **Not a portfolio of everything.** Volume is not the argument. A project that
  works but doesn't shift perspective dilutes the ones that do.
- **Not a blog.** Writing is welcome when it argues the claim. It is not a
  standing obligation, and an empty writing section costs more than no writing
  section.
- **Not a place to be modest.** "An early attempt," "a work in progress," "a
  rough sketch" — this kind of hedging reads as honesty and functions as
  self-sabotage. Ship it or don't, but don't apologize for it in public.

## The editorial test

A project earns a place on the homepage when you can finish this sentence in one
line, without mentioning yourself:

> **After using this, you'd see ______ differently.**

If the only honest answer describes a feature ("you'd see the schedule"), the
project isn't ready to be shown — or the framing isn't found yet. If the answer
requires two sentences of setup, the framing isn't found yet either.

Worked examples (as they appear on the homepage):

| Project | The line | Its structure |
|---|---|---|
| Seasonal | Keep the meal. Change the season. | imperative pair |
| State of the League | Who's rising, who's fading, and why. | paired questions, then the reason |
| Cash Compounders | A price is a forecast. Some are too gloomy. | claim, then the catch |
| World Economies | Twelve economies, read like annual reports. | number, then analogy |
| The Local Season | Not the best month to visit. The month a city is most itself. | negation, then correction |
| Morning Brief | Yesterday's game, and what it sets up tonight. | past into future |
| World Cup Guide | Know what's at stake before kickoff, not just who's playing. | negation, then inventory |
| Debt Cycle Explainer | The slow arithmetic behind a sudden currency crisis. | slow against sudden |
| Operation Epic Fury | The shape of a spiral, drawn while it was happening. | mechanism, then provenance |
| Dockside Market | The price of fish, and what it gives away about the water. | object, then revelation |

Retired from the homepage in November and December 2026: Why Today ("A day's
news, turned into the question it quietly raises") and Must Watch ("Twenty
games tonight. One is worth your evening"). Their pages still resolve; they are
not linked.

## Copy rules

- **Write the shift, not the origin story.** "Built because I was frustrated
  with…" is about me. "Twenty games tonight, one is worth your evening" is about
  the reader. Same slot on the page, opposite direction.
- **No hedging adjectives.** Small, simple, rough, early, quick — cut them all.
- **Specific beats clever.** Numbers, nouns, and stakes. "Twenty games" is
  better than "a lot of games."
- **If a line could describe someone else's project, rewrite it.**
- **One line per project.** If it needs a paragraph, it needs a project page.
- **Vary the structure.** The third column above exists to be checked. No two
  projects should share a sentence shape, and "not X, but Y" is the one that
  creeps — it is genuinely right for The Local Season and World Cup Guide, and
  it would be a tic at four. Dockside used to be a third until it was rewritten.
- **Don't restate the title.** The Debt Cycle Explainer's line used to say
  "compounding" and "debt", both already in the name. A description that repeats
  the title spends its only sentence saying nothing new.
- **Let the shift be felt, not announced.** "Yesterday's game, and what it sets
  up tonight" beats "the story behind tonight's game" — the second one tells the
  reader there is a story instead of showing them one.
- **The labels carry the facts.** Cadence, scope and dates live in the status
  chip, so the description never has to spend words on "daily" or "monthly".

## Design

Rebuilt in November and December 2026 after a simpler personal site made the
case for plain text: one column, no images, nothing to wait for.

**Text only, one file.** The homepage is a single HTML file with inline CSS and
a few lines of JS for the theme toggle: about 10 KB, no web fonts, no
screenshots, no scroll animation. It should appear the moment someone taps the
link. The project screenshots in `assets/projects/` are no longer used.

**Palette: Classic.** White ground, near-black text, one blue (`#2563c9`; dark
mode `#7aa7f2` on `#16181b`). Blue is reserved for the second half of the
headline, so the claim is the one thing in colour. Project names are
near-black and turn blue with an underline on hover. The rest of the site (the
shared stylesheet, the Morning Briefs, Morning Edition, feedback) uses the same
tokens; the team briefs keep their own team accent.

**Hierarchy carries the lifecycle.** Three groups, each quieter than the one
above it, separated by a hairline rule:

- **Working on now**: 20px bold names, full-strength description, a small blue
  dot before the status. Seasonal, State of the League, Cash Compounders, World
  Economies.
- **Still tinkering**: same layout at 17px, muted description. The Local Season.
- **Point in time**: 16px regular names, small muted description. Morning Brief
  (off-season), World Cup Guide, Debt Cycle Explainer, Operation Epic Fury,
  Dockside Market.

An earlier pass gave every project the same weight and the page blurred into
one list; the tagline and the project names were the same blue and the same
size. Don't flatten it again.

**Copy length.** Descriptions in Working on now should fit on one line on a
phone. Lower tiers may wrap rather than lose the half of a line that makes it
work ("sudden" in the Debt Cycle line, "Not the best month to visit").

**Header and footer** are the same on every page: name and "Building in San
Diego" on the left, the theme toggle on the right; LinkedIn, GitHub and email
as centred icons at the bottom. No text links in the footer.

## Theme

Resolution order:

1. **A deliberate choice.** Clicking the toggle stores `theme-choice`, and that
   wins from then on, on that browser, on every page.
2. **Phones default to dark.** With no stored choice, a viewport 640px wide or
   narrower is stamped dark before first paint.
3. **Otherwise the operating system**, via `prefers-color-scheme`, followed live.

Two rules worth keeping:

- **Only a click writes to storage.** An earlier version persisted the theme on
  every page load, so a first visit silently pinned it forever. Keep `setItem`
  inside the click handler and nowhere else.
- **The bootstrap stays inline in `<head>`, above the styles**, so a stored
  choice never flashes the opposite theme on first paint.

## Structure

The homepage is the work. There is no separate projects index.

Group projects by **how actively they're being worked on**, not by topic:

- **Working on now**: still being built and improved, on a cadence.
- **Still tinkering**: real and live, improved now and then.
- **Point in time**: finished on purpose, paused for the season, or retired.

A taxonomy by kind of shift ("Worth your attention", "Patterns underneath",
"Where you are") was tried and dropped when two of its three groups collapsed.
The thesis lives in the headline and the one-line shift under each project.

## Status

Each project carries a short factual status; cadence and scope live there so
the description never spends words on them.

- Working on now and Still tinkering show scope or cadence: "December edition",
  "NFL & NBA", "Daily", "12 economies", "24 cities". Update Seasonal's edition
  label each month.
- Point in time shows a date, plus **Retired** when something built to keep
  going was stopped (Dockside Market still serves February prices), or
  **Off-season** for something seasonal (Morning Brief).

**Complete vs Retired is worth protecting.** Lumping them together would either
flatter the thing that broke or insult the projects that finished.

**Morning Brief runs in the MLB season only.** The four team workflows are
scheduled March 20 to October 31 and skip the off-season. Its homepage status
changes back to live in March.

## Open threads

- **Naming.** "Before You Go" was the working name for what now ships as **The
  Local Season**. The homepage uses the live brand so the title matches what a
  visitor sees on arrival. Pick one name and retire the other.
- **Seasonal's URL** is `/seasonal-basket/` because that's the repo name, but
  the product is called Seasonal everywhere else. Rename the repo, or accept the
  mismatch.
- **Morning Brief in the off-season.** The link goes to the Padres page,
  which shows the last brief of the season all winter. Consider an off-season
  note on the brief pages.
- **Same Sun, Different Day** doesn't exist yet and is probably the single
  purest version of the idea: sunrise/sunset data as a way of understanding how
  a place feels. The raw material is already in The Local Season's schema
  (`daylight`, `socialHours`, `energy`, `streetLife`, `momentum` — all marked
  "not yet rendered").
- **The essay.** `writing/building-things-that-arent-your-job.html` is an early,
  pre-positioning draft of this argument, framed around "finance people make
  decent product thinkers." It's still published but no longer linked from
  anywhere — one post isn't worth a footer slot. Writing comes back when there's
  an essay that argues the claim at the top of this document.
