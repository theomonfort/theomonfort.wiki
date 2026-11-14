The workshop rebuilds a simplified version of this Playbook site together with Copilot. It has 15 steps, about 195 minutes in total (as of 2026-11-14). Live pages: `https://theomonfort.github.io/theomonfort/en/handson/<stepSlug>/`.

## Hands-on Workshop Steps

| # | Step | Minutes | Summary |
|---:|---|---:|---|
| 1 | [INTRO: About this workshop](https://theomonfort.github.io/theomonfort/en/handson/intro/) | 5 | Welcome to the GitHub Copilot workshop! |
| 2 | [INTRO: Setup](https://theomonfort.github.io/theomonfort/en/handson/intro-2/) | 15 | In this section you'll copy the hands-on repository from a template and open it in a Codespace to start working (or work locally if you can't use Codespaces). |
| 3 | [PLAN: MCP Servers](https://theomonfort.github.io/theomonfort/en/handson/plan-mcp/) | 10 | In this step, you'll review and add MCP (Model Context Protocol) Servers that give Copilot access to external tools. |
| 4 | [PLAN: Instruction](https://theomonfort.github.io/theomonfort/en/handson/plan-instruction/) | 15 | In this step you'll create Copilot instruction files — the playbook of rules Copilot must follow. |
| 5 | [PLAN: Skills](https://theomonfort.github.io/theomonfort/en/handson/plan-skills/) | 5 | In this step you'll install the Agent Skills used in the workshop. A skill is a set of instructions that teaches Copilot how to handle a specific task, summoned automatically when your prompt matches. |
| 6 | [CODE: Copilot Chat](https://theomonfort.github.io/theomonfort/en/handson/code-copilot-chat/) | 30 | Your PLAN-side harness (MCP, Instructions, Skills) is now in place. It's time to design the implementation in Copilot Chat's Plan mode, then let Agent mode build it all in one go. |
| 7 | [REVIEW: Copilot Code Review](https://theomonfort.github.io/theomonfort/en/handson/review-copilot-code-review/) | 15 | While Copilot is implementing the site, let's set up automatic Copilot Code Review to run on every PR. |
| 8 | [CODE: Cloud Agent](https://theomonfort.github.io/theomonfort/en/handson/code-cloud-agent/) | 20 | Have Cloud Agent implement presentation mode before Test & Secure, then delegate other Issues from Step 6. |
| 9 | [TEST & SECURE: Dependabot](https://theomonfort.github.io/theomonfort/en/handson/test-secure-dependabot/) | 3 | Turn on Dependabot to scan your dependencies for vulnerabilities. Setup takes just a few clicks. |
| 10 | [TEST & SECURE: CodeQL](https://theomonfort.github.io/theomonfort/en/handson/test-secure-codeql/) | 2 | Turn on CodeQL to scan your code for security vulnerabilities with static analysis. |
| 11 | [TEST & SECURE: Actions](https://theomonfort.github.io/theomonfort/en/handson/test-secure-actions/) | 15 | Write Playwright E2E tests so the Presentation site's keyboard navigation doesn't break, and set up a GitHub Actions workflow that runs them automatically on every PR. |
| 12 | [PLAN: Hooks](https://theomonfort.github.io/theomonfort/en/handson/plan-hooks/) | 10 | Set up Hooks as a guardrail so Copilot (Chat / CLI / Cloud Agent, etc.) won't rewrite files you don't want it touching — like the `.github/` configs or `package-lock.json`. We're about to run multiple agents in parallel via the CLI in the next chapter, so having a safety net in place beforehand is… |
| 13 | [CODE: CLI](https://theomonfort.github.io/theomonfort/en/handson/code-cli/) | 30 | Inspect checkpoint3's existing 3D Galaxy or build it manually, then add ambience with Copilot CLI. Use /fleet only for independent remaining tasks. |
| 14 | [OPERATE: Agentic Workflow](https://theomonfort.github.io/theomonfort/en/handson/operate-agentic-workflow/) | 15 | Combine GitHub Actions with Copilot (AI) to experience an Agentic Workflow that detects code changes and runs autonomous tasks on its own. |
| 15 | [Congratulations](https://theomonfort.github.io/theomonfort/en/handson/congratulations/) | 5 | In this workshop, you experienced GitHub Copilot end-to-end across the PLAN → CODE → REVIEW → TEST & SECURE → OPERATE phases: |

## Equipment (32 items, as of 2026-11-14)

Equipment is the "loadout" page (https://theomonfort.github.io/theomonfort/en/skills/), grouped in 6 sections.

### skills (8)

| Name | Badge | Description |
|---|---|---|
| github-issues |  | Create, update, and organize GitHub Issues via MCP. Structure bug reports, feature requests, and tasks with labels, assignees, priorities, and dependencies. |
| github-support |  | Answers GitHub product, billing, security, and Copilot questions grounded in public sources only — every answer backed with citations and URLs. |
| grill-me |  | An interviewer that relentlessly questions plans and designs, resolving decision trees one branch at a time. A pre-implementation stress test. |
| hands-on-helper |  | Guides participants of the GitHub Copilot hands-on workshop — a signpost for repo, instructions, Playbook, and troubleshooting. |
| agentfinder |  | Search GitHub's Agent Finder to discover MCP servers, tools, skills, and agents for a task. Run `/agentfinder <what you want>` to list matches — installation is always the user's explicit choice. |
| prototyper |  | Generate 10 visually distinct, on-brand design propositions for a single UI component in one self-contained HTML file. Compare them side by side to pick a direction before building — a throwaway prototyping artifact. Run `/prototyper <component>`. |
| caveman |  | Ultra-compressed "caveman" output mode — cuts ~75% of response tokens while keeping full technical accuracy. Intensity levels `lite / full / ultra`. Say "caveman mode" or run `/caveman`. |
| md-slides-creator |  | Create one Markdown file that works as both a reference document and a slide deck split on H2 headings. Structure playbook frontmatter, slide-sized sections, and visual blocks. Run `/md-slides-creator <topic>`. |

### workflows (6)

| Name | Badge | Description |
|---|---|---|
| PLAN → IMPLEMENT → VALIDATE | CORE | The canonical cycle. create-plan to articulate intent → implement-plan to ship in phases → validate-plan to verify success criteria. Ideal: one full loop every 30 minutes. |
| RESEARCH FIRST | INTRO | Day one in an unknown repo: research-codebase to grasp the whole, then feed that into create-plan. Wipes out the "running blind" class of incidents. |
| CRITIQUE LOOP |  | create-plan → rubber-duck to find holes → iterate-plan to fix → implement-plan. The more important the change, the earlier you slot critique in. |
| BUG-HUNT |  | Reproduction script → research-codebase to find the cause → small fix → tests added → describe-pr. "Create a reproducible state before asking the AI to fix it." |
| PR HANDOFF |  | implement-plan to build it → describe-pr to narrate it → create-handoff to pass the baton. "How you leave things" defines your reputation. |
| PARALLEL EXPLORE |  | For big investigations, don't go solo — dispatch several explore agents in parallel. Splitting angles (performance / design / dependencies / security) makes consolidation easy. |

### custom-agents (6)

| Name | Badge | Description |
|---|---|---|
| rubber-duck | BUILT-IN | The "duck" that critiques plans and implementations from an independent angle. Running important decisions through it dramatically cuts accidents. |
| code-review | BUILT-IN | Dedicated reviewer for PRs / change diffs. Focuses on bugs, security, and logic errors — never touches style. Extremely high signal-to-noise. |
| explore | BUILT-IN | Lightweight agent optimized for parallel research. Shines when you need to dispatch several independent investigations at once and consolidate the results. |
| codebase-locator |  | A super-powered grep for "where was that feature again?". Searches in natural language and returns related files in bundles. |
| codebase-pattern-finder |  | Finds similar implementations and existing patterns with concrete examples. Prevents reinventing the wheel. |
| web-search-researcher |  | Pulls together external docs and current best practices. Great for library updates and API research. |

### mcp-servers (2)

| Name | Badge | Description |
|---|---|---|
| [Context7](https://github.com/upstash/context7) |  | Injects up-to-date documentation and code examples for libraries and frameworks straight into your prompt. Prevents hallucinations from stale training data. |
| [Playwright](https://github.com/microsoft/playwright-mcp) |  | Browser automation. The AI can directly drive E2E test generation, screenshots, and data extraction from the web. |

### cli-plugins (4)

| Name | Badge | Description |
|---|---|---|
| gh skill | BUILT-IN (PREVIEW) | Built-in preview command in GitHub CLI v2.90.0+. `gh skill install <repo> <name>` drops a skill into project or user scope instantly. |
| [gh extension](https://docs.github.com/cli/extensions) |  | GitHub CLI's extension ecosystem. `gh extension install` extends the `gh` command with community-built tools. |
| [Copilot CLI MCP servers](https://docs.github.com/copilot/github-copilot-in-the-cli) |  | Registering an MCP server with Copilot CLI lets the agent call external tools right from the terminal. |
| [Custom agents](https://docs.github.com/copilot) |  | Defined in `.copilot/agents/` as YAML / Markdown — bundles role, model, and allowed tools into a purpose-built agent. |

### vscode-extensions (6)

| Name | Badge | Description |
|---|---|---|
| [GitHub Copilot](https://marketplace.visualstudio.com/items?itemName=GitHub.copilot) | MUST | The completion engine itself. Receive inline suggestions and confirm with Tab — the base equipment for AI-driven development. |
| [GitHub Copilot Chat](https://marketplace.visualstudio.com/items?itemName=GitHub.copilot-chat) | MUST | Chat + agent mode + edit mode. Handles cross-file changes and even runs terminal commands. |
| [GitLens](https://marketplace.visualstudio.com/items?itemName=eamodio.gitlens) |  | Per-line blame, history, and PR integration. Lets you hand the AI "who wrote this, and why" as context. |
| [Error Lens](https://marketplace.visualstudio.com/items?itemName=usernamehw.errorlens) |  | Inline errors and warnings at end of line. The AI verification loop becomes dramatically faster. |
| [Pretty TypeScript Errors](https://marketplace.visualstudio.com/items?itemName=yoavbls.pretty-ts-errors) |  | Formats TypeScript's gnarly error messages so they're readable for humans and AI alike. The "wall" of type errors gets a lot lower. |
| [MCP for VS Code](https://code.visualstudio.com/docs/copilot/copilot-mcp) |  | Extension that lets you call MCP servers directly from VS Code's chat. Pairs naturally with Copilot Chat. |

## Repository-local Copilot customizations

| Path | Contents |
|---|---|
| `.github/skills/` | `frontend-design`, `md-slides-creator`, `prototyper` |
| `.github/agents/` | `coder`, `designer`, `orchestrator`, `planner` custom agents |
| `.github/instructions/` | `frontend.instructions.md` (retro JRPG design tokens, path-scoped to UI files) |
| `.github/copilot-instructions.md` | Repository-wide Copilot instructions |
| `.github/hooks/` | Hook examples and guard scripts (see [Agentic Workflows and Automation](https://github.com/theomonfort/theomonfort/wiki/Agentic-Workflows-and-Automation)) |
