# Penumbra · ConstitutionalContract

> Part of [**Penumbra**](https://github.com/luch91/penumbra) -- a grimoire of GenLayer Intelligent Contract primitives that treat AI-validator disagreement as a measurement instrument, not a bug. This repo holds one primitive, extracted so it can be deployed, forked, and reused independently. The parent repo has the full 20-primitive catalog, the thesis, and cross-primitive design docs (CLAUDE.md, DECISIONS.md).

### 8. ConstitutionalContract ✅ `contracts/constitutional_contract.py`
- **Purpose.** A rulebook in prose whose amendments must stay consistent with immutable core principles.
- **Consensus.** `non_comparative`: core principles + proposed amendment are deterministic input; validators verify the leader's consistency ruling, defaulting to reject on any ambiguity (same conservative posture as IntentLock).
- **State.** `core: DynArray[str]` -- immutable in the literal sense: no method in this contract ever writes to it after the constructor, not just documented as immutable. `body: str` grows by one appended, numbered clause per accepted amendment. `amendments: DynArray[Amendment]` logs every proposal, accepted or rejected, as a governance audit trail.
- **API.** `propose_amendment(text) -> accepted: bool` · `read_constitution()` · `core_count()` · `get_core(i)` · `count()` · `get_amendment(id)`.
- **Reuse.** DAO charters, protocol policy, agent operating agreements.
- **Note.** `core_principles` is a `|`-delimited string, not a list (the proven AmbiguityGuard `options` workaround for list-typed calldata) -- `|` was chosen over AmbiguityGuard's comma since principles are full sentences that may themselves contain commas.

## Build & test

Targets the `py-genlayer` runner, pinned to a runner hash (see the `# { "Depends": ... }` header in `contracts/constitutional_contract.py`) -- floating tags like `py-genlayer:test` are rejected at deploy, since every validator must resolve to the same runner binary or consensus breaks.

- **Studio:** paste `contracts/constitutional_contract.py` into [studio.genlayer.com](https://studio.genlayer.com), deploy, and exercise the read/write methods directly.
- **CLI:** `genlayer deploy --contract contracts/constitutional_contract.py --args ...`
- **Tests** (requires Python 3.12+):
  ```bash
  conda create -n genlayer python=3.12 -y && conda activate genlayer
  pip install -r requirements-dev.txt
  gltest --network studionet
  ```
  Tests assert invariants (preconditions, dedupe, ledger math, score ranges) rather than exact LLM wording -- a borderline case may occasionally need a re-run since the underlying model is non-deterministic; that's expected, not a bug.

## License

MIT. See `LICENSE`.
