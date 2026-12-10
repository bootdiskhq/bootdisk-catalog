# Replay bounded late-DTX source observations

Maintenance branch, 6 December 2026. Replays the Knuser-era quiz and duplicate
physical-section selectors used for the last three-CD publication. Ordinary
entries retain their existing behavior; only explicit quiz/physical-section
claims select this validation path.

The original primary metadata bytes, hash and inventory identity must agree.
Qualified hashes and fixed physical occurrence selectors are checked; source raw
and normalized title/description must equal the preserved section. This is source
wording, not an installed-product or license conclusion.

The earlier local implementation imported a parser from bootdisk-ingest at runtime.
That import is removed here: Catalog independently replays the few qualified
section rules using the standard library, so installation and CI do not depend on
an unmerged sibling checkout. The newer HTML version projection on current main
is retained, unlike the older local full-file copy.

Acceptance checks all 205 original manifest entries (71 + 71 + 63) through both
source_context and assess_manifest. The matching Ingest maintenance branch is
required to generate these observations anew. Workshop introduction supplements
and their new source-reference contract remain separate work.

Final standalone suite: 192 discovered, 184 passed, 8 optional integration tests
skipped. No Ingest checkout is on PYTHONPATH in this run. Local HTTP service
tests ran with permission to bind an ephemeral loopback port. Skipped tests are
not reported as passed.
