# AI Skills

Open-source AI agent skills for developers, maintained by [EveryDev.ai](https://www.everydev.ai/).

## Skills

| Skill | What it does |
| --- | --- |
| [learn-with-me](skills/learn-with-me/SKILL.md) | Turns your coding agent into a tutor while you work on a real engineering problem. |

## Install

```sh
npx skills add EveryDevAi/ai-skills --skill learn-with-me
```

You can also copy the skill directory into your agent's supported skills directory. See the [Agent Skills specification](https://agentskills.io/specification).

## Use

Ask your agent to use `learn-with-me`, or use `/learn-with-me` if your agent supports skill slash commands.

- **Quick:** A short concept walkthrough (about 10 minutes).
- **Practice:** Work through a real problem (about 45 minutes; default).
- **Deep:** Explore a topic from first principles at your own pace.

Example: "Use learn-with-me in practice mode to help me understand why this React component renders twice."

No scripts, services, or extra API keys are required by the skill. Your agent and optional tools may have their own costs.

## License

[MIT](LICENSE).
