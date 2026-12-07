# Roothe skills for coding agents

An [Agent Skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) that gives your coding agent the Roothe API reference, so it can integrate Roothe image and video generation into your application.

## Install

**Claude Code**

```
/plugin marketplace add Roothe-co/roothe-skills
/plugin install roothe@roothe-skills
```

**Other agents that read skills:** copy `plugins/roothe/skills/roothe-api` into your agent's skills folder.

## Use

1. Create an API key in the Roothe dashboard under **API Keys**.
2. Set it where your code runs: `export ROOTHE_API_KEY=...`
3. Ask your agent, for example: "Add Roothe video generation to my app: create a 5-second video, wait for it and save it."

The skill tells the agent to read your enabled models, your prices and limits (`GET /v1/models`) and your balance (`GET /v1/balance`) from the API instead of guessing them. No prices are stored in this repository.

The reference files are generated from the Roothe API Reference; changes made here are overwritten by the next release.
