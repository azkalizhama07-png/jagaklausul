# JagaKlausul — GenLayer Intelligent Contract

Terms-drift sentinel for critical clauses. An owner registers 2-6
baseline clauses tagged critical/normal (at least one critical) plus
the public URL of the current version; duplicate title+URL watches are
rejected. Validators independently fetch the page and grade each clause
PRESERVED / WEAKENED / MISSING / CONTRADICTED by meaning, not wording,
agreeing on the outcome bucket and near-identical verdicts. Drift
scoring is deterministic: critical weakened/missing 40, critical
contradicted 60, normal weakened/missing 15, normal contradicted 25,
capped at 100. Any broken critical clause or drift >= 50 is
MATERIAL_DRIFT; smaller drift is MINOR_DRIFT; an unreachable page
grades MISSING so silence never looks like compliance. One
different-domain mirror recheck is allowed before finalizing. Holds no
funds; it is a public early-warning record.

Contract (Studionet, chain 61999):
0x3b6eb6f07fFE8Ea09f81619B7b4aA99EaB76D63c
Deploy tx:
0x763dbf3e33af759b0847f516d9d16e8161f636ea7d12b04b1afdce2003496b35

Demo JK-1 (example.com documentation commitments vs current page):
MINOR_DRIFT, drift 15. Both critical clauses PRESERVED in new wording;
the normal registration clause is no longer stated (MISSING).
Check tx 0x4b56c5a3d2961b4472ab841b8ef1498edde814689d7dad555592bf6224459fe4
Finalize tx 0x606f19d10170e29cbd717acb3750af3f52fb8441dd58c0d30804f9353a84d941

Demo JK-2 (coffee-shop commitments the page never made):
MATERIAL_DRIFT, drift 95, and a mirror recheck against RFC 2606 did
not rescue it (all clauses MISSING on the mirror too).
Check tx 0x92b0c4ee3f5b1372405b76c619b5a2f15acb0c5fe375bb8dd5fe57a7f54cc301
Recheck tx 0x2b0209f68ad70194fec2965d3ecc7d77230028d9bd99045c4ad63cc04e352bf6
Finalize tx 0x8566b1cc42cc4670a0d4c9f6ba23a923127593d2ba6ea51d804ca628e45f78b7

Deterministic rejection proof: a duplicate title+URL watch reverted
on-chain (tx
0x230f2026797d682653273c4619352580d4d55724855af5a873f364f73fde3bf5).

API: register_watch(title, clauses["critical|text"|"normal|text", ...],
source_url) -> check -> recheck_mirror(mirror_url) | waive_recheck ->
finalize; views get_watch, list_watches, get_counters.
