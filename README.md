# Missing Bits — Claude Code Plugins

Marketplace of [Claude Code](https://code.claude.com) plugins by Missing Bits.

## Installation

```bash
# Add the marketplace (one-time)
/plugin marketplace add missing-bits/claude-plugins

# Install a plugin
/plugin install <plugin>@missing-bits
```

## Plugins

| Plugin | Docs | Description |
|--------|------|-------------|
| `working-process` | [README](plugins/working-process/README.md) | Spec-driven working process: grilling-session, architect-session, system-designer-session, process-status, process-setup, review-loop and sync-rules skills, architect and plan-adversary verdict agents, two verdict-free consultation agents, propagation-auditor and integrity-auditor audit agents, the `wp-phrase-check`, `wp-document-check` and `wp-decision-coverage` commands, distributed process rules |
| `python-standards` | [README](https://github.com/missing-bits/python-standards#readme) | Python coding standards for uv + ruff + pytest + pyright: area skills, code-review stack, plan-review checklist, distributed toolchain rule |
| `salesforce-standards` | [README](https://github.com/missing-bits/salesforce-standards#readme) | Salesforce coding standards for the sf CLI toolchain: area skills (Apex, Apex triggers, LWC, Flow, data/security model, legacy UI), code-review stack, plan-review checklist, distributed toolchain rule |
| `project-memory` | [README](plugins/project-memory/README.md) | In-repo project memory: committed Team memory (`docs/memory/`) and per-user Private memory (`.claude/memory/`), with `memory-review-session`, `migrate-memory`, and `redirect-memory` skills, distributed as a Rules payload |
| `tooling-standards` | [README](https://github.com/missing-bits/tooling-standards#readme) | Standards for working with developer tools |
| `elixir-standards` | [README](https://github.com/missing-bits/elixir-standards#readme) | Elixir coding standards for the Mix + ExUnit + Ecto + Phoenix toolchain |

## License

[MIT](LICENSE)
