# Bridge Quota Pilot

![License: MIT](https://img.shields.io/badge/license-MIT-blue)
![Python 3 stdlib only](https://img.shields.io/badge/python-3%20stdlib%20only-teal)
![Price: $1](https://img.shields.io/badge/price-%241-violet)
![Tests: 37 passing](https://img.shields.io/badge/tests-37%20passing-green)

**Route each task to the best free model you registered, before its
daily quota runs out.**

You juggle several free models: one strong but scarce, one light
but plentiful, one that reads images. The strong model gets spent
on routine work, then the hard task arrives and the quota is gone.
Bridge Quota Pilot is the small router that stops that.

This page is a showcase for the paid Agensi skill ($1); the full
package (SKILL.md workflow, script, playbook, examples, tests) is
delivered through Agensi, not mirrored here.

## What it does

- **register** — each model once: your capability scores per task
  type (0-5), the daily limit you entered, current use, reset hour.
- **route / fallback** — pick the strongest model with headroom
  (`best`), or spend the weakest sufficient model and keep strong
  ones in reserve (`preserve`). Every route shows the full fallback
  order with warnings: capability drop, low headroom, single point
  of failure, or no eligible model.
- **record** — log usage after each call; threshold warnings at
  70/85/95 percent of the entered limit.
- **plan** — simulate a batch of tasks against entered limits
  before spending any quota. Records nothing.
- **table / status** — capability table that exposes task types
  owned by a single model, plus usage bars and warnings.

## Example (invented registry, captured run)

```text
$ quota_pilot.py route code --state state.json
Route code -> ExampleStrong (capability 5, 2 of entered 10 left, strategy best)
Fallback order:
  1. ExampleStrong (capability 5, 8/10 used) eligible
  2. ExampleLight (capability 3, 0/50 used) eligible
WARNING: Capability drop in fallback chain: ExampleStrong scores 5 for code,
next fallback ExampleLight scores 3. Expect weaker output there.
```

Model names and numbers above are invented examples, not any
provider's real quota.

## Honest limits, up front

- Every quota limit is **entered by you and labelled UNVERIFIED**
  in every output. Providers change free quotas, reset rules, and
  model availability without notice, and live provider quota data
  may be unavailable.
- The tool **never contacts a provider**, holds no API keys, and
  **never claims a quota figure is accurate**. It does arithmetic
  on your entered numbers; check the provider when it matters.
- Capability scores are your judgement, not benchmarks.
- Per-minute caps, rolling windows, and provider timezones are not
  modelled. The router advises and records; it does not call
  models, and it never helps evade provider limits.

## Technical notes

Python 3.8+, standard library only, no network. State is a JSON
file you point it at; writes are atomic. `--json` on every
command; exit codes 0 ok, 1 no eligible route / past entered limit
/ strict warnings, 2 bad input. 37 golden tests pass locally
(2026-12-30). Built as a SKILL.md skill plus script, adaptable to
Claude, ChatGPT, Cursor, Codex, Gemini, Copilot, Windsurf, and
other SKILL.md agent setups that can run a local script; tested
locally, not separately certified inside each named product.

## License

MIT. Paid skill ($1) on Agensi; this repository page is the
showcase.

## Agensi

Listed on Agensi: https://agensi.io/skills/bridge-quota-pilot (pending review at the time of publishing; the page goes live once approved).
