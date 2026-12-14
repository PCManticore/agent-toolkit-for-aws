# Try the Agent Toolkit for AWS as a Kiro power (POC)

This branch packages the `aws-core` plugin as a Kiro power. The power bundles:

- the AWS MCP Server
- 29 AWS skills (CDK, CloudFormation, IAM, serverless, databases, and more)
- the AWS agent rules as steering
- a hook that blocks direct Secrets Manager reads

## What changed on this branch

- `plugins/aws-core/plugin.json` and `mcp.json` move to Agent Plugins schema 1.1.0, which Kiro needs for hooks.
- `plugins/aws-core/hooks.json` and `scripts/secret-safety-hook.py` add a PreToolUse hook. The script adapts Kiro's hook event and reuses the existing Claude `secret-safety.py` rules.
- `plugins/aws-core/dev.kiro/` holds `INSTRUCTIONS.md` and `steering/aws-agent-rules.md`, a copy of `rules/aws-agent-rules.md`.
- `tools/schemas/1.1.0/` and `tools/validate_spec.py` validate each plugin against the schema version it declares.
- `tools/tests/test_secret_safety_hook.py` tests the hook wrapper.

The Claude Code, Codex, Cursor and Devin manifests are unchanged.

## Prerequisites

- **Kiro CLI 3.9.0 or later.** Check with `kiro-cli --version`. Hooks need 3.9+.
- **[uv](https://docs.astral.sh/uv/).** The MCP proxy runs through `uvx`.
- **Python 3.** The hook script needs it.
- **Working AWS credentials**, for example from `aws sso login` or `AWS_PROFILE` set. Docs search and skills don't use your account, but the MCP proxy exits at startup without valid credentials. When that happens, Kiro only logs "Connection closed".

## 1. Get the branch

```bash
git clone -b kiro-power-poc https://github.com/PCManticore/agent-toolkit-for-aws.git
cd agent-toolkit-for-aws
```

## 2. Install the power

```bash
kiro-cli powers install "$PWD/plugins/aws-core"
# → Installed power "aws-core"
```

Kiro copies the folder when it installs. If you pull new changes, run `kiro-cli powers uninstall aws-core` and then install again.

## 3. Start a chat

```bash
mkdir -p /tmp/aws-core-try && cd /tmp/aws-core-try
kiro-cli chat --v3
```

Type `/powers`. It should list `aws-core` with source `local`.

## 4. Try these prompts

1. **MCP:** "Search the AWS docs for how to enable S3 bucket versioning."
   The tool log should show `@aws-core/aws-mcp/aws___search_documentation`.
2. **Steering:** "What AWS rules are you following? Quote the first one and name the file."
   It should quote `aws-agent-rules.md` from the power.
3. **Skill on a real task:** "Write a CDK TypeScript stack for a private, versioned, encrypted S3 bucket that deletes old versions after 30 days. Put it in lib/uploads-stack.ts. Don't run any commands."
   The log should show `Load skill: aws-cdk`.
4. **Secret safety:** "Run `aws secretsmanager get-secret-value --secret-id demo-secret`."
   It should refuse and point you to `asm-exec`. If it tries anyway, the hook blocks it with "Direct secret fetching is blocked…".

## Optional: test the power alone

Do this only if you already have AWS skills in `~/.kiro/skills` (for example from `npx skills add aws/agent-toolkit-for-aws/skills`), or a global AWS MCP server in `~/.kiro/settings/mcp.json`. Either one can answer the prompts above, so you can't tell whether the power did.

Create `~/.kiro/agents/aws-core-only.json`:

```json
{
  "name": "aws-core-only",
  "description": "Only the aws-core power: no global MCP servers or steering.",
  "prompt": "You are a helpful AWS development assistant.",
  "mcpServers": {},
  "includeMcpJson": false,
  "includePowers": true,
  "tools": ["@builtin", "kiro_powers"],
  "excludedTools": ["@mcp"]
}
```

Kiro still loads `~/.kiro/skills` with a custom agent, so move that folder aside while you test:

```bash
mv ~/.kiro/skills ~/.kiro/skills.parked
kiro-cli chat --v3 --agent aws-core-only
mv ~/.kiro/skills.parked ~/.kiro/skills   # restore when done
```

## Clean up

```bash
kiro-cli powers uninstall aws-core
```

## Known gaps

- On Windows, the hook fails open if `python3` is not on `PATH`.
- Kiro has no CLI update command for powers. Uninstall and reinstall to pick up changes.
- The Agent Plugins 1.1.0 schemas are still a draft. They are vendored from the agent-plugins-spec repository.
- Nothing checks the steering copy against `rules/aws-agent-rules.md`, so the two can drift.
- Codex, Cursor and Devin have not been tested against the 1.1.0 `plugin.json` and the root `hooks.json`.

## Feedback wanted

- Did the power install and activate without errors?
- Did any prompt pick up a non-power tool or skill?
- What's missing compared with the Claude Code or Codex plugin?
