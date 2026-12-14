# JagaKlausul — GenLayer Intelligent Contract

Terms-drift sentinel for critical clauses. An owner registers 2-6
baseline clauses tagged critical/normal (at least one critical) plus
the public URL of the current version; duplicate title+URL watches are
rejected. Validators independently fetch the page and grade each clause
PRESERVED / WEAKENED / MISSING / CONTRADICTED by meaning, not wording,
agreeing on the outcome bucket, the exact drift score and the
per-clause drift points — consensus binds the score, not just the bucket. Drift
scoring is deterministic: critical weakened/missing 40, critical
contradicted 60, normal weakened/missing 15, normal contradicted 25,
capped at 100. Any broken critical clause or drift >= 50 is
MATERIAL_DRIFT; smaller drift is MINOR_DRIFT; an unreachable page
grades MISSING so silence never looks like compliance. One
different-domain mirror recheck is allowed before finalizing. Holds no
funds; it is a public early-warning record.

Contract (Studionet, chain 61999):
0x292b55e6E839a6cf30b62FC4B2b51dE094C5A36a
Deploy tx:
0x20002f9bf694a9c818b6d00bd11048f0eb39b4d1c383fb420ce03b6e543232e0

Demo JK-1 (example.com documentation commitments vs current page):
MINOR_DRIFT, drift 15. Both critical clauses PRESERVED in new wording;
the normal registration clause is no longer stated (MISSING).
Check tx 0xf8020d83675360c4070c076c29a52c4c8719a12a8fda8b532d98644d24f57e25
Finalize tx 0x3c1e382fca841adf9171dc5fa759ee3373a2800176f7156fb0de3ee7313678c7

Demo JK-2 (coffee-shop commitments the page never made):
MATERIAL_DRIFT, drift 95, and a mirror recheck against RFC 2606 did
not rescue it (all clauses MISSING on the mirror too).
Check tx 0xdab677f244f228073d7dff7e92fe0ae7f7002dd233c4a9b1209b5786596496a2
Recheck tx 0xb3207819cb9560f0dd62ae7b77a59e9927157b26056ead6662813d981fd0c8d9
Finalize tx 0x0cbb50e737f1aca5d83c4f2f2ed53367467c2de173aae2f4a861640e8ce5aa49

Deterministic rejection proof: a duplicate title+URL watch reverted
on-chain in the demo run.

API: register_watch(title, clauses["critical|text"|"normal|text", ...],
source_url) -> check -> recheck_mirror(mirror_url) | waive_recheck ->
finalize; views get_watch, list_watches, get_counters.
