# Agent Kit — a small web team for OpenCode

Four subagent prompts that split a web build into planning, building, review and
testing. Written for [OpenCode](https://opencode.ai), in Vietnamese.

The point is not more agents. It is one narrow job per agent, an explicit
output format, and hard limits on what each agent may touch.

| Agent | Role | May write files |
|---|---|---|
| `planner` | Turn a vague brief into a spec, user flow and task list with acceptance criteria | No |
| `builder` | Build the UI and API from the spec, inside the task scope | Yes |
| `reviewer` | Review the diff against the spec: bugs, security, performance, dead code | No |
| `tester` | Prove or disprove each acceptance criterion with tests | Tests only |

## Install

Copy the `agents/` folder into your OpenCode project:

```bash
cp -r agents /path/to/project/.opencode/
```

Or copy individual files to `~/.config/opencode/agents/` to use them everywhere.
Restart OpenCode, then pick an agent with `Tab` or `@planner`.

`opencode.json` in this repo is a minimal starting config.

## Notes

- The `model:` field is intentionally left out. Each agent inherits the model
  you select, so the kit does not pin a provider that may not exist on your
  account. Add `model: provider/model` to any agent if you want a fixed one.
- Tool restrictions use the `tools:` map (`write`, `edit`, `bash`, `task`).
  Remove a line if your workflow needs that tool.
- The prompts reference these OpenCode skills: `design-taste-frontend`,
  `ui-ux-pro-max`, `perfect-docs`, `prototype`, `code-review`, `tdd`. Install
  them or delete those lines.
- `steps` caps how many turns an agent may take before it stops.

## Why this shape

- The planner cannot edit or run shell, so it cannot quietly implement.
- The builder cannot spawn subagents, so work stays in one place.
- The reviewer cannot write, so findings come back as text, not drive-by edits.
- Every agent ends with a fixed output shape, which keeps hand-offs small.

## License

MIT
