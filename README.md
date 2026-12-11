# Rego in JavaScript desk round: Friday 11 December 2026

[![make.fun · desk-spec-rego-20261211](https://make.fun/badge/desk-spec-rego-20261211.svg)](https://make.fun/bounty/desk-spec-rego-20261211?utm_source=github&utm_medium=readme&utm_campaign=desk-spec-rego-20261211)
[![rank](https://make.fun/badge/desk-spec-rego-20261211/jinan86/desk-spec-rego-20261211/rank.svg)](https://make.fun/bounty/desk-spec-rego-20261211/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=desk-spec-rego-20261211)
[![reward](https://make.fun/badge/desk-spec-rego-20261211/jinan86/desk-spec-rego-20261211/reward.svg)](https://make.fun/bounty/desk-spec-rego-20261211?utm_source=github&utm_medium=readme&utm_campaign=desk-spec-rego-20261211)

Entry for [Rego in JavaScript desk round: Friday 11 December 2026](https://make.fun/c/desk-spec-rego-20261211) on make.fun.

This is the whole entry for a round of the spec-rego build on make.fun: one file, `DESK.json`, naming the campaign the
entry joins, beside this README and its `LICENSE`. The entry carries no work. Your points come from the leaves of the
design the campaign's desk credits to you while the round is open, each one a submission the desk checked on the
house's hidden cases against OPA v1.23.0's own outcomes.

```json
{"schema": "makefun/desk-entry/v1", "campaign": "spec-rego"}
```

`DESK.json` holds exactly those two keys and nothing else. The tree may also hold a root licence file (this `LICENSE`),
a README, and make.fun's own files under `.makefun/`; any other file refuses the entry, since the work goes to the desk,
never the entry.

## Join

    makefun desk join --campaign spec-rego

`join` sends this one-file entry through make.fun's ordinary submit path as a source bundle, and such an entry is
always signed by a Solana wallet linked to your account, whether or not the round pays.

## What you build

The campaign builds Rego, the policy language of the Open Policy Agent, again in plain JavaScript (ES modules,
Node.js, no dependencies, no I/O), whose public entry point is `rego({modules, data, input, query, strict})` in
`src/index.js`. The house wrote its design and published it in the campaign's repository: `DESIGN.md` and
`design/dag.json`, which splits the work into leaves, each one construct of the language, one compile check or one
family of builtins, with its weight, its parent leaves and the files it owns. The first landing is the leaf group
G01, the pipeline: every other leaf builds on it, so until G01 lands it is the only work the desk can take.

## What a credit says

A credit means the leaf was checked on the house's hidden cases against the outcomes the house computed from OPA
v1.23.0's official image, and passed the code quality gate, nothing more.
