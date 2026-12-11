# Unified Agent Configuration example Marketplace

**Version:** 1.0.0

This repository demonstrates AgentCtl conformance profiles and agent defaults. Its `.agentctl/config.yaml` declares four profiles:

| Profile | Activation | Content |
| --- | --- | --- |
| `base` | Forced at the repository root | One message-only hook for every supported AI and Git event (12 AI and 8 Git hooks) |
| `java` | Optional | Java lint and unit test instructions, plus a `SessionStart` example hook |
| `react` | Optional | React lint, unit test, and build instructions, plus a `SessionStart` example hook |
| `playwright` | Optional | Playwright browser test instructions, plus a `SessionStart` example hook |

The base hooks print `This is a message from the base hook for the <eventname> event.` They do not run checks or block commands. Their frequent output is intentional for testing. Each technology profile also has an `AGENTS.md` snippet that AgentCtl merges into the managed instructions at the selected scope. The sample commands in those snippets should be adjusted to the target project's actual build files and scripts.

The Marketplace also supplies `.agentctl/agents/codex/config.toml` and `.agentctl/agents/claude-code/settings.json`. AgentCtl merges these defaults into the corresponding managed agent homes during setup and update.

## Use in a local private project

Add this entry to `marketplaces` in the private project's `project.yaml`:

```yaml
marketplaces:
  - type: local
    source: ../marketplace-dummy
    agentctl: true
    plugins: false
```

The `source` path is relative to `project.yaml`. `plugins: false` is required here because this example provides AgentCtl profiles but no agent plugins. Keep any existing Marketplace entries in the same list. An organization can distribute shared settings by publishing a Marketplace like this one with forced profiles.

Run `agentctl setup` once to select optional profiles and confirm their hooks. For example, select `java` at the root or `react` for `frontend` and `playwright` for `playwright` if those paths are declared in `project.paths[]`. AgentCtl saves those choices in the private project's `.agentctl/selections.yaml`. Other developers can use `agentctl update` after checking out that private project. The forced `base` profile applies automatically; an update also picks up changes to forced hooks.

AI hooks from an optional path profile run only in that path. Git hooks are repository-wide, so optional path profiles here contain only AI hooks. AgentCtl writes the selected profile snippets into the managed `AGENTS.md` files in the public checkout. Native agents may ask the user to trust project hooks before executing them.

To use this Marketplace through GitHub, replace the local entry with `type: github` and `source: UnifiedAgentConfiguration/marketplace-dummy` while keeping `agentctl: true` and `plugins: false`.
