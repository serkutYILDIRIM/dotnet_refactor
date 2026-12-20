# .NET Refactor

Review C# and .NET code, prioritize SonarQube-style findings and assess NuGet upgrades in VS Code with GitHub Copilot. The first report stays in chat. No commands run and no files change until you approve the next step.

**[Install .NET Refactor in VS Code](https://vscode.dev/redirect?url=vscode%3Achat-agent%2Finstall%3Furl%3Dhttps%253A%252F%252Fraw.githubusercontent.com%252FserkutYILDIRIM%252Fdotnet_refactor%252Fmain%252F.github%252Fagents%252Fdotnet-refactor.agent.md)** | [Review the agent file](./agents/dotnet-refactor.agent.md)

## Use the agent with one file

1. Review the agent file, then open the install link above in desktop VS Code. Choose **User** to use it across projects or **Workspace** to share it with one project. Keep the filename `dotnet-refactor.agent.md`.
2. Open a .NET project, start a new Copilot chat and select **.NET Refactor** from the **Agent** dropdown.
3. Describe your goal. No repository clone, skill, helper script or SonarQube server is required. Build, test and version checks use your project's own tools.

If the link is blocked, run **Chat: Open Customizations** in VS Code, open **Agents**, and create a new user or workspace agent named `dotnet-refactor`. Replace the template with the complete [agent file](./agents/dotnet-refactor.agent.md), including the YAML header, and save.

### Try these prompts

```text
Review this solution and recommend the highest-impact change.
Review only changes since main. Do not edit anything.
Check OrderService for complexity, duplication and missing tests.
Compare the attached SonarQube findings with the current code.
Check Sales.slnx for NuGet updates and explain the runtime risks.
Review layer dependencies and suggest supported C# features.
```

### Optional: `/dotnet-refactor`

The slash command is a shortcut for the same agent instructions, not a prerequisite. For this shortcut only, add [SKILL.md](./skills/dotnet-refactor/SKILL.md) alongside the agent in the **same scope**. Choose one row, not both:

| Scope | Agent | Optional slash command |
| --- | --- | --- |
| Copilot user | `~\.copilot\agents\dotnet-refactor.agent.md` | `~\.copilot\skills\dotnet-refactor\SKILL.md` |
| Workspace | `.github\agents\dotnet-refactor.agent.md` | `.github\skills\dotnet-refactor\SKILL.md` |

In a new chat, type `/dotnet-refactor` or `/dotnet-refactor packages review only`. If an entry is missing, check the selected scope under **Chat: Open Customizations**.

## What the report tells you

- **Code quality:** where an issue occurs, the smallest useful fix and the test that would catch a regression. The agent separates new issues from existing debt and manual findings from real analyzer or SonarQube diagnostics.
- **NuGet health:** who owns each version, which projects consume it and whether a smaller stable release is available. Every proposal includes runtime impact, evidence, checks and rollback, even for a patch. SDK, C# language and target framework migrations are out of scope.
- **Evidence gaps:** if local data cannot establish the current diagnostics or package versions, the agent offers specific checks or accepts reports you supply. Checks may write build outputs or query configured feeds. They never grant permission to refactor or upgrade.

For example, a pricing library might have releases `1.0.4`, `1.2.0` and `2.0.0`. A single latest-version query can hide the first two. With your approval, the agent uses separate native `dotnet` queries to compare patch, minor and major options.

### Example: a runtime risk worth checking

> **U01: Fixture.Pricing 1.0.0 -> 1.0.4 (patch, illustrative).** The checkout uses this library to apply a 10% discount at 100. A change from `>=` to `>` would compile but charge 100 instead of 90 at the threshold. Before and after the update, check that inputs 99, 100 and 101 return 99, 90 and 90.90. If any result differs, stop, restore the previous reference and lock file, and rerun those cases.

## Choose the next step

Reply in the same chat using IDs from your report. These are examples, not additional slash commands.

| Your message | What the agent does |
| --- | --- |
| `Run checks only: quality and NuGet.` | Collects the approved evidence, refreshes the report and waits. |
| `Apply only R01.` | Applies and verifies that refactoring only. |
| `Show me a code example for R02 first.` | Explains the proposal without changing any files. |
| `Approve all proposed items.` | Applies only the proposed `R` refactorings, **not** package updates. |
| `Approve updates U01 and U02.` | Applies the listed stable patches or minors individually, checking each before continuing. |
| `Approve major M01 Example.Library 2.0.0.` | Approves one major upgrade in a separate decision for that package and version. |
| `Cancel.` | Discards the plan without making changes. |

After each approved change the agent compares diagnostics, tests and observable behavior against the baseline. A failed check, unexpected dependency change or new runtime risk stops the work. The final report separates verified results from pending checks.

The agent reports in English. Its approval workflow does not replace VS Code's permission controls. Use **Manual Approvals** and review the changes.

## Design references

These are sources of ideas, not required plugins.

| Source | What this workflow adapts |
| --- | --- |
| [.NET refactoring](https://github.com/dotnet/skills/blob/main/plugins/dotnet/skills/csharp-refactoring/SKILL.md), [compatibility](https://github.com/dotnet/skills/blob/main/plugins/dotnet/skills/dotnet-breaking-changes/SKILL.md) and [test review](https://github.com/dotnet/skills/blob/main/plugins/dotnet-test/skills/test-review/SKILL.md) | Symbol-aware edits, hidden consumers and tests that detect behavior changes. |
| Awesome Copilot [C#/.NET Janitor](https://github.com/github/awesome-copilot/blob/main/agents/csharp-dotnet-janitor.agent.md), [TDD Refactor](https://github.com/github/awesome-copilot/blob/main/agents/tdd-refactor.agent.md) and [Refactor](https://github.com/github/awesome-copilot/blob/main/skills/refactor/SKILL.md) | Target-aware modernization, approval and small, verified steps. |
| [SonarSource agent skills](https://github.com/SonarSource/sonarqube-agent-plugins/tree/master/skills) and [C# rules](https://github.com/SonarSource/sonar-dotnet/tree/master/analyzers/rspec/cs) | Rule-specific review, duplication and coverage evidence, followed by rechecking the same issue. |
| [Code Simplifier](https://github.com/anthropics/claude-plugins-official/blob/main/plugins/code-simplifier/agents/code-simplifier.md), [Addy Osmani's simplification skill](https://github.com/addyosmani/agent-skills/blob/main/skills/code-simplification/SKILL.md) and [Matt Pocock's architecture skill](https://github.com/mattpocock/skills/blob/main/skills/engineering/improve-codebase-architecture/SKILL.md) | Focus on changed paths, debugging clarity and the cost of crossing module boundaries. |
| [Desloppify](https://github.com/peteromallet/desloppify) and [Ruff for Python](https://docs.astral.sh/ruff/linter/#fix-safety) | Prioritize mechanical and manual findings together, distinguish safe edits from changes in behavior. |
| [OpenRewrite for Java](https://docs.openrewrite.org/authoring-recipes/recipe-conventions-and-best-practices) and [Go fix](https://go.dev/blog/gofix) | Preview focused changes, protect unaffected cases and check that repeating a fix is a no-op. |
| [Renovate](https://docs.renovatebot.com/key-concepts/dashboard/), [npm/pip dependency upgrade skill](https://github.com/mrigankad/dependency-upgrade/blob/main/SKILL.md) and [.NET package maintenance](https://github.com/dotnet/skills/blob/main/plugins/dotnet-nuget/skills/convert-to-cpm/SKILL.md) | Separate upgrade approvals, release-note review, shared version ownership, lock checks and rollback. |

Implementation references: VS Code [custom agents](https://code.visualstudio.com/docs/agents/reference/custom-agent-file-reference) and [skills](https://code.visualstudio.com/docs/agents/reference/agent-skills-reference); Microsoft Learn [C# versions](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/configure-language-version), [API compatibility](https://learn.microsoft.com/en-us/dotnet/core/compatibility/library-change-rules), [architecture](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/common-web-application-architectures), [analyzers](https://learn.microsoft.com/en-us/dotnet/fundamentals/code-analysis/overview), [package listing](https://learn.microsoft.com/en-us/dotnet/core/tools/dotnet-package-list), [updates](https://learn.microsoft.com/en-us/dotnet/core/tools/dotnet-package-update) and [central package management](https://learn.microsoft.com/en-us/nuget/consume-packages/central-package-management).
