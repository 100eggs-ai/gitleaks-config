# 100eggs fleet secret-scan config

The shared [gitleaks](https://github.com/gitleaks/gitleaks) config and reusable CI workflow for the
100eggs fleet. Adopted from [align.me's system](https://github.com/FunnelGuy/shared-resources) —
their rule design, their reasoning; the comments in `.gitleaks.toml` are theirs and worth reading.

## Why this repo is public and tiny

It holds exactly three things a CI job must be able to read, and nothing else:

| Path | What it is |
|---|---|
| `shared-configs/gitleaks/.gitleaks.toml` | The one canonical config. Derived — see below. |
| `.github/workflows/secret-scan.yml` | The reusable workflow every fleet repo calls. |
| `shared-configs/gitleaks/caller-secret-scan.yml` | Template for the per-repo caller. |

A reusable workflow in a **private** repo fails callers twice, and both were hit live during
rollout: it cannot be invoked without an org Actions access grant, and even with the grant the
job's `GITHUB_TOKEN` stays scoped to the caller, so checking the config out dies with
`fatal: repository ... not found`. The fix is either a stored PAT or a public config. Publishing
only the rules — which describe what a secret *looks like*, not what any secret *is* — costs
nothing and removes the credential entirely.

Everything else (rollout tooling, baselines, the fleet's standards) stays in the private
`shared-protocols`.

## Using it

```yaml
# .github/workflows/secret-scan.yml in a caller repo
jobs:
  secret-scan:
    uses: 100eggs-ai/gitleaks-config/.github/workflows/secret-scan.yml@<sha>
    with:
      config_repo: 100eggs-ai/gitleaks-config
      config_ref: <sha>                        # same sha as `uses:` — keep them together
      baseline_path: .gitleaks-baseline.json   # optional, guarded on existence
```

Pin a real commit SHA, never a branch or tag: a moving ref lets the gate's behaviour change under
a repo without review. The config travels with the pinned workflow, so there is no runtime fetch
that could fail open.

## The config is derived, not authored here

`.gitleaks.toml` is align.me's canonical file plus a title change, two rule-id renames, and three
**additive** allowlist blocks. A script in `shared-protocols` applies exactly that transformation
and asserts every anchor, so adopting an upstream change is a re-derive rather than a hand-merge.
**Do not hand-edit it** — the next re-derive silently reverts you.

Each addition is grounded in a measured finding count from a full-fleet scan, never in a guess
about what looked noisy:

| Addition | Clears | Cost |
|---|---|---|
| `*.dist-info/RECORD`, `nacl/`, `s3transfer/` paths | 833 | vendored trees skipped per-push; the history backfill still scans them |
| 7 enumerated benign env-var names | ~12 | partial — a value in the Entra shape is still caught |
| 2 mailFolder literal prefixes | 18 | a secret sharing an 11- or 37-char literal prefix, p < 1e-19 |

Net **1,262 → 392 findings with zero detection lost**, proven by a control corpus of planted
secrets rather than asserted.

## Two rules worth not relearning

1. **Never allowlist a file path to quieten a noisy scan.** align.me's one genuine leak was found
   in an iteration log — the noisiest file class they had. Key on what a value looks like.
2. **Prefer literals and format markers over shapes.** A shape that matches a benign ID class also
   matches real secrets of that shape. A literal carries no false-negative risk at all.

The identifiers listed as literals in the allowlist are opaque handles — SharePoint drive IDs,
Sheet IDs, a Teams thread id, mail folder ids. They are useless without a token for the resource
they name, which is why listing them is safe and listing their *shape* would not be.
