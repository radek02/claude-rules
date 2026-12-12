# agent-rules

Personal rules for coding agents. `RULES.md` is the single source: edit it to change the rules everywhere.

## Consumers

- Any agent: fetch `https://raw.githubusercontent.com/radek02/agent-rules/main/RULES.md` and put it in the prompt.
- Claude Code plugin (`.claude-plugin/`, `hooks/`): SessionStart hook prints `RULES.md` into every session.
  UserPromptSubmit hook re-injects a one-line style reminder on every prompt, against drift in long sessions.
  SubagentStart hook gives each subagent `RULES.md` (needs `jq`).
  Output style `ultracave` (`output-styles/`) applies automatically: system-prompt level, stronger than hooks. Overrides user `outputStyle`; subagents unaffected.
  - Local: `/plugin marketplace add radek02/agent-rules`, then `/plugin install my-rules@agent-rules`
  - Cloud: add this plugin to your account
  - GitHub Actions (`anthropics/claude-code-action@v1`):
    ```yaml
    with:
      plugin_marketplaces: https://github.com/radek02/agent-rules.git
      plugins: my-rules@agent-rules
    ```

## Upstream tracking

`RULES.md`'s communication style is adapted from caveman's `skills/ultracave/SKILL.md`.
`upstream/ultracave-SKILL.md` (+ `.sha`) is the copy it was adapted from.
`.github/workflows/upstream-check.yaml` runs monthly and opens an issue with the diff if upstream changed.
To accept: port wanted changes into `RULES.md`, then replace the baseline file and its `.sha`.
