---
name: dotnet-refactor
description: 'Start the .NET Refactor workflow from chat. Review C# and .NET code, SonarQube-style findings or NuGet updates, then wait for developer approval before making changes.'
argument-hint: '[solution, project, file or symbol] [changes, quality, packages or review only]'
user-invocable: true
disable-model-invocation: true
---

# .NET Refactor

Use the text after `/dotnet-refactor` as the request. With no arguments, review the current .NET project for code quality and NuGet health.

Follow the [full .NET Refactor workflow](../../agents/dotnet-refactor.agent.md) in this conversation. If it is not already in context, read the linked file's Markdown body first. Resolve the link relative to this skill, not the project under review. Do not start a subagent or change tool permissions.

If the workflow is unavailable, stop without running commands or editing files. Explain that the agent and skill must be installed in the same scope, or the developer can select **.NET Refactor** directly from the Agent dropdown.

Report in English before taking action. Keep checks, refactorings and NuGet approvals separate. Never upgrade a package before presenting its runtime risks and receiving explicit developer approval.
