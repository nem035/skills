# skills

Agent skills by [nem035](https://nem035.com): practical know-how an AI coding agent can load when it needs it. Each skill is a folder with a `SKILL.md` and optional reference files, in the open [Agent Skills](https://agentskills.io) format, so it works with Claude Code and any other agent that reads skills.

| Skill | What it does |
| --- | --- |
| [`llm-evals`](skills/llm-evals/SKILL.md) | Design, audit and interpret LLM evals you can trust, in any language: separate broken trials from model failures, match production, measure the wobble, compare runs case by case with a luck check, report scores with ranges, keep gates and scored evals apart, check graders and judges, and hold out a test set. In JS/TS it pairs with [agentevals](https://github.com/nem035/agentevals). Background: [How to Build an LLM Eval You Can Trust](https://nem035.com/thoughts/how-to-build-an-llm-eval-you-can-trust). |

## Install

**Claude Code**

```
/plugin marketplace add nem035/skills
/plugin install llm-evals@nem035-skills
```

**Any agent that reads skills from a folder**: copy `skills/llm-evals` into the agent's skills directory, for example `~/.claude/skills/llm-evals` (personal) or `.claude/skills/llm-evals` inside a project.

## Layout

```
skills/<name>/SKILL.md        # when to use it, and the instructions
skills/<name>/references/     # details the agent reads only when needed
.claude-plugin/marketplace.json
```

## License

MIT
