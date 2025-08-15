# hyperbeam-cook

This project contains an agent team ready to cook on hyperbeam. This team uses claude code to drive the team into action on any well defined technical problem.

## Dependencies

* nodejs - https://nodejs.org
* Claude Code - `npm install -g @anthropic-ai/claude-code`
* MCP Servers(recommended):
  - deepwiki
  - filesystem
  - firecrawl
  - memory

> For help with MCP Servers - https://docs.anthropic.com/en/docs/claude-code/mcp

 
## Setup 

In your hyperbeam project directory deploy the team with:

```
npx -y degit permaweb/hyperbeam-cook . --force
```

This should install the following files:

```
├── .claude
│   ├── agents
│   │   ├── dsl-discovery-architect.md
│   │   ├── erlang-property-tester.md
│   │   ├── erlang-systems-engineer.md
│   │   ├── erlang-test-engineer.md
│   │   ├── hyperbeam-core-dev.md
│   │   ├── hyperbeam-device-engineer.md
│   │   └── platform-architect.md
│   └── commands
│       ├── cook.md
│       └── prp.md
```

## Usage

create a new feature branch

```
git checkout -b feat/....
```

Run claude

```
claude
```

In claude, create a new prp by using the `/prp` command

```
/prp create type expression system for hyperbeam devices
```

The agent team will come up with a plan, review and modify that plan.

Once satisfied with plan then ask the team to build.

```
/cook @prp-filename
```

review solution, commit feature branch, clear and repeat

