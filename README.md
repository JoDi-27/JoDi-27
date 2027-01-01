<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
  <img src="./assets/banner-light.svg" alt="JoDi-27. Software, AI &amp; Automation, Creative Experiments." width="100%">
</picture>
</p>

I build software and tools for working with AI, from Porto, Portugal. Most of my public work is [**JoDi-SDD**](https://github.com/JoDi-SDD): spec-driven development for AI coding agents.

## JoDi-SDD

Coding agents are fast, but on bigger features they drift. They forget what was decided, say work is done when it isn't, and lose track between sessions.

JoDi-SDD turns each piece of work into a written spec that you approve one step at a time, with checks the agent can't skip.

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/workflow-dark.svg">
  <img src="./assets/workflow-light.svg" alt="The workflow in four steps. Specify: what to build, and how to prove it. Plan: small tasks, each with its own check. Implement: a task is ticked only when its check passes. Verify: every criterion checked against the code. You approve each step by running the next one." width="100%">
</picture>
</p>

- **The agent can't tick its own boxes.** A task is done when its check command passes.
- **Plans get a fresh pair of eyes.** The reviewer is an agent that never saw the session that wrote the plan.
- **Work survives the session.** A board shows every spec, its status and the next command to run.
- **It is all plain Markdown in your repository.** No build step and no service.

### Projects

<p>
<a href="https://github.com/JoDi-SDD/JoDi-SDD">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/card-jodi-sdd-dark.svg">
    <img src="./assets/card-jodi-sdd-light.svg" alt="JoDi-SDD, available: specs, reviewed plans and checked tasks, as a Claude Code plugin." width="100%">
  </picture>
</a>
</p>

<p>
<a href="https://github.com/JoDi-SDD/jsdd-runtime">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/card-jsdd-runtime-dark.svg">
    <img src="./assets/card-jsdd-runtime-light.svg" alt="jsdd-runtime, early: push a spec, and a pull request comes back for you to review." width="100%">
  </picture>
</a>
</p>

<p>
<a href="https://github.com/JoDi-SDD/jsdd-mcp">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/card-jsdd-mcp-dark.svg">
    <img src="./assets/card-jsdd-mcp-light.svg" alt="jsdd-mcp, in development: the same kit and the same rules, for any MCP client." width="100%">
  </picture>
</a>
</p>

### Try it

In a project where you use [Claude Code](https://claude.com/claude-code):

```sh
claude plugin marketplace add JoDi-SDD/JoDi-SDD --scope project
claude plugin install jsdd@jodi-sdd --scope project
```

Then run `/jsdd:init` in a session and follow [Your first feature](https://github.com/JoDi-SDD/JoDi-SDD/blob/main/docs/first-feature.md), or [Existing codebases](https://github.com/JoDi-SDD/JoDi-SDD/blob/main/docs/existing-codebases.md) if the project already has code.

It is an early release (0.x) under the MIT license, and feedback is welcome: [open an issue](https://github.com/JoDi-SDD/JoDi-SDD/issues), read the [announcements](https://github.com/orgs/JoDi-SDD/discussions), or see the [roadmap](https://github.com/JoDi-SDD/JoDi-SDD/blob/main/ROADMAP.md).
