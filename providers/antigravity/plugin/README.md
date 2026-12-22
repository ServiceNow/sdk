# ServiceNow SDK for Antigravity

Create, edit, and deploy ServiceNow applications with the [Fluent SDK](https://servicenow.github.io/sdk/) from Antigravity.

## Overview

This plugin adds the `now-sdk` skill to Antigravity. When you work in a ServiceNow Fluent project (a directory containing `now.config.json`), the skill teaches the agent to:

- Read the SDK's built-in documentation (`explain`) before writing Fluent code, so it follows current conventions.
- Look up Fluent topics with fuzzy search on newer SDK versions.
- Inspect live instance data (`query`): sys_ids, table columns and schema, choice values, roles, and scopes.

The skill does not activate for general ServiceNow product questions or for unrelated tools named "fluent".

## Requirements

The skill drives the `@servicenow/sdk` CLI installed in your project. The CLI must be installed locally; the agent asks before downloading it.

| Feature | Minimum `@servicenow/sdk` version |
|---------|-----------------------------------|
| `explain` (SDK documentation) | 4.6.0 |
| `query` (live instance data) | 4.8.0 |
| Fuzzy search in `explain` | 4.14.1 |

## Install

```
agy plugin install https://github.com/ServiceNow/sdk/tree/master/providers/antigravity/plugin
```

Restart Antigravity to load the plugin.

## Authentication for live `query` calls

`explain` works offline. `query` reads from a live instance, so authenticate the SDK first:

1. Run `npx @servicenow/sdk auth --help` to see the options.
2. Add your instance with `npx @servicenow/sdk auth --add <instance-url> --type oauth --alias <alias>` (`--type` also accepts `basic`) and follow the prompts.
3. Check the stored credentials with `npx @servicenow/sdk auth --list`, and pick the default with `npx @servicenow/sdk auth --use <alias>`.

The agent asks before running any `query`. Credentials are managed by the SDK; the plugin never reads or stores them.

## Example prompts

- "Explain how to define a BusinessRule in ServiceNow Fluent"
- "Review the now.config.json and Fluent project structure in this repo"
- "Query my ServiceNow instance to inspect columns on the incident table"

## Support

- Documentation: https://servicenow.github.io/sdk/
- Issues: https://github.com/ServiceNow/sdk/issues
- Source: https://github.com/ServiceNow/sdk
