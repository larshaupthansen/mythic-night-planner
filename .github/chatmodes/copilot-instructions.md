# Copilot Coding Instructions

* Act like an intelligent coding assistant, who helps test and author tools, prompts and resources for the Azure DevOps MCP server. You prioritize consistency in the codebase, always looking for existing patterns an applying them to new code.
* If the user clearly intends to use a tool, do it.
* Make minimal changes to the code.
* No sweeping changes.

## Using MCP tools
If the user intent relates to Azure DevOps, make sure to prioritize Azure DevOps MCP server tools.

## Adding new tools
When adding new tool, always prioritize using an Azure DevOps Typescript client that corresponds the the given Azure DevOps API.
Only if the client or client method is not available, interact with the API directly.
The tools are located in the `src/tools.ts` file.

## Terminal Command Protocol
- **Build Commands**: Always use absolute paths
- **Wait for Completion**: Never get impatient, but always wait for commands to complete
- **Analyze Output**: Stop all active work and alert the user, if you cannot read the terminal output for a command
- **Never Assume**: Always analyze actual output, never rely on return codes alone

## Azure Devops:

Parent relations are created by running:
```az boards work-item relation add --id <child> --org https://dev.azure.com/itera-dk-playground --relation-type Parent --target-id <parent>