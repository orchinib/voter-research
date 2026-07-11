# Candidate Research Prompt

A model-agnostic prompt that turns any capable LLM with web access into a rigorous, non-partisan election researcher. Point it at any race, in any district, state, or province, in any country, primary or general, and it produces plain-language candidate memos, a fact-checked claim ledger, and an issue comparison table an ordinary voter can actually use.

Built on the [Fable working discipline](https://www.anthropic.com/news/claude-fable-5-mythos-5): six gates (Interpret, Scope, Evidence, Attack, Verify, Report) that force the model to verify before reasoning, argue against its own conclusions, and label anything it could not confirm.

## Why

Local races are where fact-checking coverage is thinnest and attack ads go unchecked. National fact-checkers rarely touch a state senate primary or a city council runoff. This prompt makes any LLM do that work on demand, with sourcing standards strict enough to trust and output plain enough to read over coffee.

## Requirements

- Any LLM with live web search and page fetching (Claude, ChatGPT, Gemini, Perplexity, etc.)
- No API keys, no dependencies. It is a single prompt file.
- Models without web access are instructed to refuse rather than answer from memory.

## Quick Start

1. Open [`prompt-candidate-research.md`](prompt-candidate-research.md)
2. Copy everything below the first horizontal rule
3. Fill in the `USER INPUT` block:

```
Race:            U.S. House
District/Seat:   MN-04
State/Province:  Minnesota
Country:         USA
Election type:   general
Election date:   next scheduled
Issues I care most about (optional): housing costs, healthcare
```

4. Paste into your model of choice and run

Works for any jurisdiction: a UK constituency, a Canadian riding, a German Wahlkreis, a mayoral runoff, a school board seat.

## What You Get

| Deliverable | Description |
|---|---|
| Race Overview | What the office actually does, how the winner is decided, all ballot-qualified candidates, seat history |
| Clarification Memos | One per candidate: background, priorities, record, funding, endorsements, red flags, claims checked |
| Issue Comparison Table | Key issues x candidates, every cell cited, "No stated position found" where true |
| Claim Ledger | Every claim quoted exactly, attributed to its true speaker, rated, and sourced |
| Voter Logistics Box | Registration deadlines, ID rules, early and mail voting, from the official election authority |
| Report Card | What was verified, what was assumed, what was skipped and why, source freshness |

## Fact-Check Ratings

| Icon | Rating |
|------|--------|
| ✅ | True |
| 🟢 | Mostly True |
| 🟡 | Half True |
| 🟠 | Mostly False |
| ❌ | False |
| ⚪ | Unverifiable |

**Sourcing standard:** every rating requires at least 3 independently owned sources that did their own reporting, or 1 verifiable public government record (which needs no corroboration). Wire-story echoes count as one source. If the standard cannot be met, the claim is marked ⚪ Unverifiable, stated plainly, never guessed.

**Stance standard:** positions are attributed only from the candidate or campaign itself (website, statements, debates, questionnaires, actual voting record). Never inferred from party label or an opponent's characterization.

## Design Principles

- **Verify before reasoning.** Every fact traces to a source fetched during the session, not training memory. The official election administrator's candidate list is ground truth for who is in the race.
- **Attack your own conclusions.** The model must search for evidence against each rating before assigning it, and watch for satire, deepfakes, out-of-context clips, and name confusion.
- **Count everything.** All candidates covered, all issues filled, all claims rated. Silent skips are the classic long-task failure, so the prompt forbids them.
- **Symmetric scrutiny.** Same depth and skepticism for every candidate, no loaded framing, no endorsements. Asked "who should I vote for?", it declines and points at the table.
- **Honest uncertainty.** "Unverifiable" is a first-class answer. So is "No stated position found."
- **Subagent-aware.** On platforms that support parallel agents, an orchestrator keeps judgment (scoping, ratings, final report) while cheap workers collect evidence in parallel, with a strict artifact handoff. Falls back to sequential work with checkpoints elsewhere.

## Limitations

- Output quality tracks the model's search capability and the jurisdiction's press coverage. Sparse local coverage means more ⚪ ratings, which is honest, not broken.
- Ad transparency data is strong in the US and EU, weaker elsewhere. Ad claims outside those regions skew Unverifiable.
- A prompt cannot make a model neutral; it can only demand symmetric process. Spot-check results, especially in races you know well.
- Facts decay fast in campaigns. Re-run close to election day.

## Cost Warning

This is a deep-research prompt and it is deliberately expensive. The sourcing standard (3+ independent sources per claim, all candidates, all issues, adversarial re-checking) can drive dozens to hundreds of web searches and a large token bill in a single run, especially in crowded primaries or when subagents fan out in parallel. Before running:

- On metered APIs, set a spend limit or budget alert first. A multi-candidate race can cost real money per run.
- On subscription chat plans, expect a run to consume a meaningful chunk of your usage quota.
- Cost scales with candidate count. A 2-person general is cheap; a 9-person primary is not. Narrow the "Issues I care most about" field to cut scope.
- Subagent parallelism trades money for speed. If cost matters more than time, run it on a platform without subagents and let it work sequentially.

## Disclaimer

This tool produces research assistance, not voting advice, legal advice, or authoritative fact-checks. Verify anything consequential against the cited primary sources before repeating it. Election logistics must always be confirmed with your official election authority.

## Contributing

Issues and PRs welcome. Especially useful: sourcing standards for jurisdictions with different public-records regimes, and reports of prompt failures (with the model, race, and output attached).

## License

MIT
