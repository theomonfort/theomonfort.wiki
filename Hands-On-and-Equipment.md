The workshop rebuilds a simplified version of this Playbook site together with Copilot. It has 14 steps, about 175 minutes in total (as of 2026-11-22). Live pages: `https://theomonfort.github.io/theomonfort/en/handson/<stepSlug>/`.

## Hands-on Workshop Steps

| # | Step | Minutes | Summary |
|---:|---|---:|---|
| 1 | [INTRO: About this workshop](https://theomonfort.github.io/theomonfort/en/handson/intro/) | 5 | Welcome to the GitHub Copilot workshop! |
| 2 | [INTRO: Setup](https://theomonfort.github.io/theomonfort/en/handson/intro-2/) | 15 | Copy the hands-on repository from a template and open it in a Codespace (or work locally). |
| 3 | [PLAN: MCP Servers](https://theomonfort.github.io/theomonfort/en/handson/plan-mcp/) | 10 | Review and add MCP Servers that give Copilot access to external tools. |
| 4 | [PLAN: Instruction](https://theomonfort.github.io/theomonfort/en/handson/plan-instruction/) | 15 | Create Copilot instruction files, the rules Copilot must follow. |
| 5 | [PLAN: Skills](https://theomonfort.github.io/theomonfort/en/handson/plan-skills/) | 5 | Install the Agent Skills used in the workshop. |
| 6 | [CODE: Copilot Chat](https://theomonfort.github.io/theomonfort/en/handson/code-copilot-chat/) | 30 | Design the implementation in Plan mode, then let Agent mode build it. |
| 7 | [REVIEW: Copilot Code Review](https://theomonfort.github.io/theomonfort/en/handson/review-copilot-code-review/) | 15 | Set up automatic Copilot Code Review on every PR. |
| 8 | [CODE: Cloud Agent (optional)](https://theomonfort.github.io/theomonfort/en/handson/code-cloud-agent/) | 20 | Delegate presentation mode and its TOC to Cloud Agent, then review and merge. checkpoint2 is an alternative. |
| 9 | [TEST & SECURE: Actions](https://theomonfort.github.io/theomonfort/en/handson/test-secure-actions/) | 15 | Agree on useful tests, generate them with official Playwright agents, and run them on every PR. |
| 10 | [TEST & SECURE: Dependabot](https://theomonfort.github.io/theomonfort/en/handson/test-secure-dependabot/) | 3 | Turn on Dependabot to scan dependencies for vulnerabilities. |
| 11 | [TEST & SECURE: CodeQL](https://theomonfort.github.io/theomonfort/en/handson/test-secure-codeql/) | 2 | Turn on CodeQL static analysis. |
| 12 | [CODE: Copilot App / Projects (optional)](https://theomonfort.github.io/theomonfort/en/handson/code-copilot-app/) | 20 | Adapt reference repositories with a Copilot App Project and a Word brief. |
| 13 | [OPERATE: Agentic Workflow](https://theomonfort.github.io/theomonfort/en/handson/operate-agentic-workflow/) | 15 | Experience an Agentic Workflow that detects code changes and runs autonomous tasks. |
| 14 | [Congratulations](https://theomonfort.github.io/theomonfort/en/handson/congratulations/) | 5 | Recap of the PLAN → CODE → REVIEW → TEST & SECURE → OPERATE journey. |

## Equipment (32 items, as of 2026-11-22)

Equipment is the "loadout" page (https://theomonfort.github.io/theomonfort/en/skills/), grouped in 6 sections.

| Section | Count | Items |
|---|---:|---|
| `skills` | 8 | github-issues, github-support, grill-me, hands-on-helper, agentfinder, prototyper, caveman, md-slides-creator |
| `workflows` | 6 | PLAN → IMPLEMENT → VALIDATE (CORE), RESEARCH FIRST (INTRO), CRITIQUE LOOP, BUG-HUNT, PR HANDOFF, PARALLEL EXPLORE |
| `custom-agents` | 6 | rubber-duck, code-review, explore (all BUILT-IN); codebase-locator, codebase-pattern-finder, web-search-researcher |
| `mcp-servers` | 2 | [Context7](https://github.com/upstash/context7), [Playwright](https://github.com/microsoft/playwright-mcp) |
| `cli-plugins` | 4 | gh skill (BUILT-IN, preview), [gh extension](https://docs.github.com/cli/extensions), Copilot CLI MCP servers, Custom agents |
| `vscode-extensions` | 6 | GitHub Copilot (MUST), GitHub Copilot Chat (MUST), GitLens, Error Lens, Pretty TypeScript Errors, MCP for VS Code |

## Repository-local Copilot customizations

| Path | Contents |
|---|---|
| `.github/skills/` | `frontend-design`, `md-slides-creator`, `prototyper` |
| `.github/agents/` | `coder`, `designer`, `orchestrator`, `planner` custom agents |
| `.github/instructions/` | `frontend.instructions.md` (retro JRPG design tokens, path-scoped to UI files) |
| `.github/copilot-instructions.md` | Repository-wide Copilot instructions |
