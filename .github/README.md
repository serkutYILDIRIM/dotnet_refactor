# .NET Refactor

Review a .NET project in VS Code with GitHub Copilot, then apply only the changes you approve. The agent writes its report in English and keeps it in the chat. It does not upgrade the SDK, C# language version, .NET target frameworks, or NuGet packages.

## Getting started

1. Copy the [agent file](./agents/dotnet-refactor.agent.md) and the [skill folder](./skills/dotnet-refactor/) into the target project's `.github` directory, preserving the `agents` and `skills` subdirectories. Do not replace an existing `.github` directory.
2. Open the project root in VS Code and start a new Copilot chat.
3. Select **.NET Refactor** from the **Agent** dropdown and describe your request, or use `/dotnet-refactor` in the default Agent mode. Both follow the same [workflow](./skills/dotnet-refactor/SKILL.md).

```text
/dotnet-refactor
/dotnet-refactor Review OrderService for readability and naming
/dotnet-refactor Review only the changed files and report findings without making edits
/dotnet-refactor Review dependencies between layers in Sales.slnx and suggest supported C# features
```

## Choosing which changes to apply

For example, the agent might propose renaming a variable for clarity (`R01`) and extracting a discount condition into a separate method (`R02`). For `R02`, the report should explain how to verify that the calculated totals stay the same just below, at, and just above the discount threshold.

Reply in the same chat:

| Your message | What the agent does |
| --- | --- |
| `Apply only R01.` | Applies R01 and leaves the other proposals untouched. |
| `Show me a code example for R02 first.` | Explains the proposal without changing any files. |
| `Approve all proposed items.` | Applies and verifies the proposed changes, excluding deferred items. |
| `Cancel.` | Discards the plan without making changes. |

The approval workflow guides the agent but does not replace VS Code's permission controls. Use **Manual Approvals** and review the changes. The agent lists any checks it could not run in its final report.

If the agent or slash command is missing, check that you opened the correct workspace. Run **Chat: Open Customizations**, confirm that both entries are enabled under **Agents** and **Skills**, and start a new chat. These customizations apply only to the current workspace.

## Design references

- VS Code: [Custom agents](https://code.visualstudio.com/docs/agents/reference/custom-agent-file-reference) and [Agent Skills](https://code.visualstudio.com/docs/agents/reference/agent-skills-reference)
- .NET team: [C# refactoring](https://github.com/dotnet/skills/blob/main/plugins/dotnet/skills/csharp-refactoring/SKILL.md)
- GitHub Awesome Copilot: [C#/.NET Janitor](https://github.com/github/awesome-copilot/blob/main/agents/csharp-dotnet-janitor.agent.md) and [TDD Refactor](https://github.com/github/awesome-copilot/blob/main/agents/tdd-refactor.agent.md)
- Microsoft Learn: [C# language version configuration](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/configure-language-version), [API compatibility](https://learn.microsoft.com/en-us/dotnet/core/compatibility/library-change-rules), and [.NET application architectures](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/common-web-application-architectures)
