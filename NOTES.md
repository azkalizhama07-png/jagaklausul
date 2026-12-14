# JagaKlausul — design notes

- Equivalence: validators must agree on outcome bucket AND exact total drift AND per-clause drift points AND critical-broken pattern, recomputed from their own verdicts. Same bucket with different drift is rejected.
- Deterministic layer: drift points per level/verdict, materiality rule, counters accumulated exactly once at finalize.
- Adversarial: duplicate watch rejected, mirror must be a different domain, unreachable page = MISSING (never silent compliance), page delimited as untrusted data.
- Direct tests (deterministic layer): minor/material/no-drift boundaries and drift cap — all pass locally before deploy.
- Limitation: one page per check; multi-page terms need one watch per page or a canonical summary URL.
