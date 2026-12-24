# via54Medit Skills (Canonicalized in `veawho/via54Skills`)

All reusable Agent Skills for `via54Medit` have been consolidated into the canonical SSOT repository [`veawho/via54Skills`](https://github.com/veawho/via54Skills):

- **`via54-medit`**: Multi-source EBM literature retrieval, PICO extraction, GRADE quality appraisal, and 5-layer Go CLI + MCP architecture.
- **`via54-evidence-slide-audit`**: `anno2ppt` Phase 7 evidence matching, strict PDF bbox highlighting, and deterministic PPTEval slide audits.

The remaining `via54medit-literature-pipeline/scripts/` directory is retained strictly to satisfy `tests/test_repo_hygiene.py::TestToolchainMirror` with `scripts/hl_v3_final/`.
