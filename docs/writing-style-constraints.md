# Writing style constraints

Constraints for agent-authored prose: commit messages, PR and issue bodies, docs, chat
replies. They strip the tells of LLM register. Paste the block verbatim into a prompt, or
read it as a checklist before publishing text.

```
No antithesis. No corrective negation. No paragraph pinning. No parataxis. No summary
beats. No rhetorical crutches. No negative parallelisms. No negative anaphoras. No
contrasting pairs. No rule of three. No em dashes. No throat-clearing openers. No landing
sentences. No setup/payoff constructions. No parallel sentence structures within a
paragraph. Vary sentence length unpredictably. No stacked noun phrases. No filler
intensifiers (genuinely, really, truly, actually). No corporate-register verbs (leverage,
underscore, reflect). No nominalization. No hedging qualifiers. Write for the spoken
voice. No performed enthusiasm.
```

Source: [@0xpia](https://x.com/0xpia/status/2082473727602671690), via
[gist `ad8fe29a`](https://gist.github.com/eric-czech/ad8fe29a4014a10988e0893e2d655973).

## Presenting empirical results for humans

Orient result summaries (PR `## Results`, reports, and experiment recaps) exclusively for a smart ML reader who has never seen this codebase or session, not as a compressed log of JSON receipts:

- **Concept and rationale first:** Explain what happened and *why* in plain English before using symbols or numbers. Define metrics conceptually in words first, and explain *why* the winning option beat alternatives rather than only citing scores.
- **No stat dumps or backticked numbers:** Keep prose to one clear claim per short bullet or paragraph. Never pack parenthetical stat chains (`(r = 0.999, RMSE = 0.46, TP = 7, TN = 2)`) into narrative, and omit details easily recovered from code, receipts, or W&B. Reserve backticks strictly for code identifiers, flags, commands, and paths (never ordinary numbers, units, or scores in prose or tables).
- **Progressive disclosure (takeaways -> figures -> collapsed tables):** Lead with plain-English conceptual takeaways, then self-contained figures (takeaway heading + 1–2 sentences explaining what pattern to see, without regurgitating plotted values), and tuck summary tables and exact counts inside collapsed `<details>` dropdowns.
- **Stay inside the experiment's evidence boundary:** State only claims directly supported by this experiment's design and controls. Never tack on speculative implications for other PRs, untested regimes, or broader roadmaps; if an unexpected pattern appears outside what was controlled, state only the measured observation and its scope limit, or omit it.
- **60-second reader bar & live check:** Verify an outside ML engineer can grasp every claim in 60 seconds without looking up variable names, and check rendered math, SVGs, and `<details>` blocks live on GitHub when present.
