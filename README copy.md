# Engineering Harness v2.3
Generic, small, adaptive engineering toolkit. No domain or language assumptions, no mandatory plugins, no hooks, no network in the installer.

## Start
**Copy/paste (recommended for temporary workspaces):** [QUICKSTART.md](QUICKSTART.md) or [setup](setup/BOOTSTRAP.md) once, then [prompts](PROMPTS.md). If metadata writes are allowed, ask it to persist the profile and explicitly enable or disable learning. No files are installed in this mode.

**Project mode:** from this toolkit directory, in a terminal:
```bash
python3 install.py --project /path/to/project --setup --agents
```
Open Claude Code in the target project, run `/eh-setup persist; learning enabled` (or `learning disabled`). Review the generated profile, then run the printed finalize command yourself. Restart/reload Claude Code if the removed skill is still displayed. The setup prompt remains in this source toolkit only.

**Runtime only:** `python3 install.py --project /path/to/project --agents` (no setup). Use the copy/paste setup if needed. **Global:** `python3 install.py --global --agents` installs runtime skills and agents only; use per-project setup prompt separately. Global does not store project facts. `--skills solve review learn` installs a subset; `--dry-run` previews writes. On Windows use `py -3` if appropriate; the printed finalize command is formatted for the platform.

The installer preflights conflicts, refuses differing existing files and uses exclusive publication of complete files. It does not overwrite, change settings, or delete user files. If a filesystem does not support hard links or installation is interrupted, use copy-only mode or retry the same command; complete files are preserved. Do not run concurrent installations. Finalize requires an owned unchanged temporary skill, its receipt, and a nonempty structurally valid project profile. It removes only those owned setup files, never the toolkit itself. Changed or pre-existing setup files are left for manual review. The profile validity check is structural, not a proof of correctness. Setup can be repeated in another project. To refresh an existing profile use `/eh-learn` with permission, not a new setup.

## Start from an idea (greenfield)
Use an existing empty target directory; the installer can install there without application files. `/eh-setup` profiles the empty workspace and stops; it does not scaffold a product. Then describe your idea in natural language or run `/eh-orchestrate [idea]`. In copy-only mode, use the [standalone product prompt](prompts/greenfield.md) (no Python or native agents required).

The router selects FAST, DEEP, FEATURE or GREENFIELD. For a new product, it clarifies requirements, confirms material scope, proposes the simplest architecture and roadmap, obtains approvals and bootstraps the first runnable slice. Continue with the existing skills for subsequent approved slices. Direct commands `/eh-discover`, `/eh-architect`, `/eh-init` remain available when you want a single stage. Explicit discovery/plan-only requests never authorize edits. Planning decisions do not authorize installs, network access or deployment.

Optional planning metadata (`PRODUCT.md`, `ARCHITECTURE.md`, `ROADMAP.md` under `.claude/eh/`) is loaded only as needed; writing it requires separate explicit permission from incremental learning. If permission is absent, keep decisions in chat. Approved plans are not verified project facts.

**Upgrade:** the installer intentionally refuses differing files. Use copy-only mode or review and migrate the previous owned runtime files manually, retaining custom changes and project memory, then rerun `--dry-run` before installing. Never delete the entire `.claude` directory. New skills and specialists can be installed selectively; include `orchestrate discover architect init` for the full greenfield workflow.

## Everyday workflow
Use [short prompts](PROMPTS.md) once the runtime or quickstart is loaded. Standalone variants retain the full base policy for fresh sessions. Original prompt paths remain compatible.
`/eh-investigate [bug]` → `/eh-test [scenario]` → `/eh-fix [cause]` → `/eh-review` → `/eh-deliver`. For small work: `/eh-solve [task]`. For new features: `/eh-plan` → `/eh-implement`. Resume with `/eh-learn resume`.

## Learning and efficiency
The base runtime policy is short. Existing skills and individual product stages use explicit invocation; the router alone is eligible for automatic invocation. Routing is instructional, not guaranteed. Specialists are optional. No automatic full repo scans, repeated validation or full memory reload. Project memory lives in `.claude/eh/` and is updated by the assistant only when enabled, with evidence, deduplication and bounded size. Do not store secrets or commit project memory without permission. No automatic execution or guaranteed memory updates: these are instructions, not enforced hooks. Do not confuse shorter code or output with measured token savings. For actual measurement compare comparable tasks using available usage reporting and test outcomes.

Optional playbooks are in `playbooks/` and not installed by default; use only as needed. Optional [Ponytail](https://github.com/DietrichGebert/ponytail) can be installed separately if authorized; our minimal-change rules already work without it. Installed mode uses native [skills](https://code.claude.com/docs/en/skills), [memory](https://code.claude.com/docs/en/memory) and optional agents. Global rules are installed in the personal Claude directory; project memory remains local.

In third-party environments, confirm permission for external materials, installation and metadata writing. Do not export project content. Respect workspace policies and repository ownership.
