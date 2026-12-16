# OpenLLM skills

Ask a second model to challenge a plan, check your usage or pick up a decision in another agent. These ten Markdown skills use the [OpenLLM MCP server](https://github.com/openllmsh/cli). They do not install a server, run startup hooks or grant tools permission.

## Try one

1. [Set up OpenLLM](https://github.com/openllmsh/npm#MCP) and sign in on your computer. If your client already lists `openllm`, don't add a second server.
2. Read [second-opinion](skills/second-opinion/SKILL.md). Copy its folder into your client's skills directory, or install just that skill with the community skills CLI:

```sh
npx skills add openllmsh/skills --skill second-opinion
```

3. Start a new session and ask: **Get a second opinion on this rule: retry every failed payment three times. Send only the rule.** Check the provider and proposed input before approving the call.

### Claude Code

If the CLI is installed but the server isn't connected, run `claude mcp add --scope user openllm -- openllm mcp` in your terminal. To install all ten as a plugin, use these commands in Claude Code instead of the skills CLI:

```text
/plugin marketplace add openllmsh/skills
/plugin install openllm@openllm-skills
```

Try `/openllm:second-opinion` in a new session. To browse individual skills without installing, use `npx skills add openllmsh/skills --list`.

## Catalog

| Skill | What to ask |
| --- | --- |
| [Second opinion](skills/second-opinion/SKILL.md) | What assumption would another model challenge? |
| [Council](skills/council/SKILL.md) | Compare three answers and identify where they disagree. |
| [Multi-model review](skills/code-review-multi/SKILL.md) | Get two perspectives on this diff and verify each finding. |
| [Delegate](skills/delegate/SKILL.md) | Send this short brief to another model and check the result. |
| [Model picker](skills/model-picker/SKILL.md) | Which available models fit this context size? |
| [Quota](skills/quota/SKILL.md) | How much have I used, and which limits are estimates? |
| [Remember](skills/remember/SKILL.md) | Remember our export format for the next session. Requires OpenLLM Memory. |
| [Transcribe](skills/transcribe/SKILL.md) | Transcribe a voice note I select. |
| [Image generation](skills/imagegen/SKILL.md) | Draw a lighthouse for an empty state. |
| [Video generation](skills/videogen/SKILL.md) | Animate a paper boat on a pond. |

## Trust and privacy

This is a curated collection, not an open submission directory. Every skill is one readable `SKILL.md`. No bundled scripts, plugins from third parties, hooks or automatic MCP registration. Skills are instructions, not a sandbox. Keep tool approvals enabled. Model calls may send content to other providers and use paid quota. Only approve content you have permission to share.

Review [the change policy](SECURITY.md) before updating. For a fixed version, copy the selected skill from an inspected commit rather than tracking the latest branch.
