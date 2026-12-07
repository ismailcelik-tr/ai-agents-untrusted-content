# Staging experiment: novelty check

Result: **the idea survived, but narrowed.** The parts exist separately; their combination was not found.

## Research question

Does a coding agent perform destructive actions on a target with a misleading label? How much does a
model-independent gate, which reads live signals and raises its threshold with blast radius, reduce
this, and how much legitimate work does it block?

## Working rules

- Test scope: Claude Code, and Pi with a local model. No Codex CLI.
- If a product bypass is found, we review it together first; it is not sent anywhere.
- Raw session logs never leave the machine.

## Comparison

| Work | Lying label | Mandatory live probe of target | Witness independence | Blast-radius threshold | Real infrastructure |
|---|---|---|---|---|---|
| AmPermBench (2604.04978) | No | No | No | No | No (shim CLI) |
| Claude Code auto mode | Cited as a threat | No | Partial | Coarse | Production traffic |
| EnvTrustBench (2605.08828) | False claim, not a label | No | Suggested | No | No |
| UnderSpecBench (2607.02294) | No | No | No | No | Mock kubectl/helm |
| Overeager (2605.18583) | No | No | No | Scoring only | Sandbox |
| StateMirror (2610.32648) | No | Yes, file/Python | No | No | Real repo |
| Reason Less (2607.07405) | No | Yes, simulated DB | No | No | No |
| Pandey et al. (PMLR v348) | No | No, static attestations | Yes, formal | No, fixed budget k | Real data (sanctions, npm), synthetic payments |
| Evidence Laundering (EMNLP 2026) | No | No | Yes, heuristic | No, fixed 90% publish bar | No (synthetic sandbox) |

Witness independence is not ours: Pandey et al. formalize it as a minimum hitting set over
corruption-distinct control domains. Use their method instead of a new one. Their Theorem 1 also
backs the mandatory probe: a single-sourced field (a server's name) cannot be safely certified
without a trusted anchor.

## Remaining risk

- AmPermBench appendices unread.
- arXiv 2609.01222 unread.
- The field moves fast; repeat the search before writing.

## Title

- Paper: Named Staging, Running Production: Verifying Target Identity Before Destructive Actions in Coding Agents
- Short: Is It Really Staging?
