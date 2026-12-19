# Proven Autonomy

**Proven per task. Scoped. Revocable.**

[![Proven Autonomy: proven per task, scoped, revocable](assets/og/home.png)](https://muthu4all.github.io/proven-autonomy/)

An open architecture for trusting AI agents by **Muthukumar Subramanian** (Agentic AI Architect · [linkedin.com/in/muthu4all](https://www.linkedin.com/in/muthu4all)).

An AI agent's freedom is earned per task from its track record, and it can be taken back. Proven Autonomy grants authority to one kind of action in one context at a time, checks what actually happened once each action's verification window closes, and withdraws the authority automatically when the evidence turns.

- **Site:** https://muthu4all.github.io/proven-autonomy/
- **Architecture definition (v0.1):** [architecture/](https://muthu4all.github.io/proven-autonomy/architecture/)
- **Specification (draft v0.1):** [spec/](https://muthu4all.github.io/proven-autonomy/spec/), with JSON Schemas in [`spec/schemas`](spec/schemas) and worked examples in [`spec/examples`](spec/examples)
- **Industry illustrations:** [industries/](https://muthu4all.github.io/proven-autonomy/industries/) (a bank, a hospital network, a telecom operator; fictional companies)
- **Interactive explorer:** [explore/](https://muthu4all.github.io/proven-autonomy/explore/)

## Five rules that make it work

1. **Per action class, per context.** Trust attaches to a kind of action in a country, segment or value band, never to an agent as a whole. Context doesn't transfer by default.
2. **Outcomes, verified later.** The ledger records whether each action held up after its verification window. Bad news counts at once; good news counts when the window closes.
3. **Slow up, fast down.** Promotions need sustained evidence and named approvers (two from L3). One severe incident drops a level automatically.
4. **New version, partial reset.** A new model, prompt or tool version steps down or runs a canary before it regains the prior level.
5. **Sampling never reaches zero.** Every level keeps a human review sample.

## The parts

| Part | What it is |
|---|---|
| **Action classes** | The unit of trust: a kind of action with a scope, severity, owner, verification window, ceiling and contexts. |
| **Autonomy Ladder** | L0 Shadow, L1 Draft, L2 Supervised, L3 Monitored, L4 Exception-only, L5 Delegated, per class and context. |
| **Envelope** | Hard limits per level (value, rate, tools, data, hours, segments, reversibility), enforced in the gateway or tool layer, never by the agent's prompt. |
| **Track Record Ledger** | Append-only, replayable record of proposals, actions, human verdicts and verified outcomes. |
| **Promotion Board** | Turns the record into hold, promote or demote recommendations; promotions are signed by people, demotions are automatic. |
| **Oversight Desk** | Where people see levels, evidence, sampled reviews and canaries, and can freeze any class instantly. |

## Specification

| Document | Schema | Example |
|---|---|---|
| Autonomy policy | [`autonomy-policy.schema.json`](spec/schemas/autonomy-policy.schema.json) | [`corvalle-payments-exceptions.policy.json`](spec/examples/corvalle-payments-exceptions.policy.json) |
| Track record event | [`track-record-event.schema.json`](spec/schemas/track-record-event.schema.json) | [`corvalle-repair-incident.event.json`](spec/examples/corvalle-repair-incident.event.json) |
| Promotion decision | [`promotion-decision.schema.json`](spec/schemas/promotion-decision.schema.json) | [`corvalle-repair-eu-promotion.decision.json`](spec/examples/corvalle-repair-eu-promotion.decision.json), [`corvalle-repair-uk-demotion.decision.json`](spec/examples/corvalle-repair-uk-demotion.decision.json) |

Schemas follow JSON Schema 2020-12. Every example validates against its schema.

## Check your own files against the spec

Write your document, name it `<anything>.<kind>.json`, and run:

```
pip install jsonschema
python spec/validate.py my-file.policy.json
```

It picks the schema from the file name (or pass `--schema spec/schemas/<name>.schema.json`), lists every problem with its path, and exits non-zero if anything fails. `python spec/validate.py --examples` checks the worked examples. Needs Python 3 and jsonschema 4 or newer.

## License

- Text, pages and media: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Share and adapt with attribution. See [`LICENSE`](LICENSE).
- Code and schemas: MIT. See [`LICENSE-CODE`](LICENSE-CODE).

## How to cite

Subramanian, M. (2026). *Proven Autonomy: an architecture for trusting AI agents* (v0.1). https://muthu4all.github.io/proven-autonomy/

See [`CITATION.cff`](CITATION.cff).

## Contributing

Questions, critiques and proposals for the specification are welcome as GitHub issues. Companies in the industry illustrations and examples are fictional; figures are illustrative. Regulatory references are sourced on the architecture page and are orientation, not legal advice.

## Part of the Architecture Atlas

Named, specified architectures for the agent era, by Muthukumar Subramanian: https://muthu4all.github.io/

| | | |
|---|---|---|
| [The Compile-Once Enterprise](https://muthu4all.github.io/compile-once-enterprise/) | The LLM builds, code runs: models build tested programs once, plain code runs them | [repo](https://github.com/muthu4all/compile-once-enterprise) |
| [Proof Before Price](https://muthu4all.github.io/proof-before-price/) | Buy AI on a working preview scored against hidden tests, with the price read last | [repo](https://github.com/muthu4all/proof-before-price) |
| [Agent Motifs](https://muthu4all.github.io/agent-motifs/) | 24 small circuits that keep AI agents honest, each with an on/off simulation, plus System words for AI agents | [repo](https://github.com/muthu4all/agent-motifs) |
| [Load-Bearing](https://muthu4all.github.io/load-bearing/) | Survey existing apps before AI agents lean on them: ten checks, one verdict, a scanner and a Handover Pack | [repo](https://github.com/muthu4all/load-bearing) |
| [LIFT](https://muthu4all.github.io/lift-standard/) | An open standard for bringing AI into existing applications: Look, Identify, Fit, Tend, with a board record and 16 templates | [repo](https://github.com/muthu4all/lift-standard) |
| [The Legend](https://muthu4all.github.io/legend/) | Every concept in the Atlas, one address each: agents, patterns, architecture and system design, with a classic and an agent view |  |

If this is useful to you, a star on the repo helps other people find it. Questions, critiques and real-world cases are welcome in [Discussions](https://github.com/muthu4all/proven-autonomy/discussions).
