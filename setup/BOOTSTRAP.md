# One-shot project initialization
Read repository instructions first. Inspect git status (do not revert), README, manifests, scripts, entrypoints and representative tests. Follow only relevant paths; exclude generated/vendor files, secrets and unrelated modules. Identify stack, boundaries, data flow, contracts, conventions, safe local checks and material risks. Start with a small discovery pass (roughly 12 files, expand only to answer a specific gap). Run a small safe local check if available and authorized; otherwise say not run. No production changes, dependency installs or external calls. Separate observed facts from hypotheses. Record pre-existing check failures before edits when a safe baseline check is available. Stop discovery when evidence is sufficient for a safe next decision; do not scan for completeness.
If local metadata writing is authorized by the user, create `.claude/eh/PROJECT.md` using this exact structure (do not overwrite an existing profile without approval):
```
# Project profile
## Stack and boundaries
- [verified fact + path]
## Conventions and contracts
- [verified fact + path]
## Checks
- [command, observed result or not run]
## Risks and unknowns
- [known risk or unknown]
## Learning policy
- Writes: enabled or disabled (explicit user choice; default disabled)
```
Keep at most 12 factual bullets, 2200 characters target; no placeholders, no secrets. For larger repositories, record entrypoint paths rather than full architecture. Create no other files. If the user did not authorize writes, return the profile in chat. Stop after initialization; do not implement a task. In staged mode, after profile is written and reviewed, print the installer-provided finalize command for the user to run; never remove files yourself. If profile already exists, inspect and reuse it rather than rediscovering everything. Report remaining unknowns and next action. In copy-only mode nothing needs removal.
