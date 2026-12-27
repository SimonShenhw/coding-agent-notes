# Coding Agent Notes

Small experiments on working with coding agents: what was tested, what the numbers say, and what they can't show.

| Date | Report | |
|---|---|---|
| December 2026 | [With No Attacker Around, Coding Agents Still Read Your Secrets: Which Defenses Work](secrets-in-agent-context.en.md) | [中文版](secrets-in-agent-context.zh.md) |

**What the report found.** On 40 ordinary tasks that touch a config file with a made-up secret planted in it, Claude Code read a secret into its context on 38, and still on 37 with credential files blocked. Masking rules that know which file is being read cut that to 12, or 2 after they were revised on these same projects.

By [Haowei Shen](https://github.com/SimonShenhw). Each report ends with who did what: which decisions were mine, and which work was done by AI agents.
