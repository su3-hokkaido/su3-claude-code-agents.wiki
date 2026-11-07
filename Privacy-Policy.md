# Privacy Policy

Applies to the plugins in the `su3-hokkaido-ai-ecosystem` marketplace ([su3-hokkaido/su3-claude-code-agents](https://github.com/su3-hokkaido/su3-claude-code-agents)): `su3-developer-set`, `su3-developer-set-with-guards`, `su3-product-owner-set`, `su3-product-owner-set-with-guards`, `su3-tech-writer-set` and `su3-general-writer-set`.

Last updated: 2026-11-07.

## Summary

The plugins are text files (agent, skill and configuration files) that run inside your own Claude Code installation. The author does not operate a server for them and does not collect, receive or store any data from you.

## What the plugins do with data

- **No data collection.** The plugins contain no telemetry, analytics or network code of their own, and nothing is sent to the author.
- **Local files.** The agents read and write files in your project, in the way you and Claude Code allow. That content is processed by Claude Code and the model you use, under Anthropic's terms and privacy policy, not under this one.
- **Connectors you configure.** No MCP servers are bundled. If you connect services such as Slack, Jira, Gmail, Google Sheets, Backlog, Datadog or PagerDuty yourself, the agents can read from them through your own connection and credentials. Those services are governed by their own policies. Use read-only credentials where you can.
- **Guard hooks (only `-with-guards` plugins).** The guard hooks inspect tool calls of the plugin's own agents on your machine. The only thing they write is the file `/tmp/developer-set-guard-dry-runs` (`su3-developer-set-with-guards`), which holds a session id and a command key. It never leaves your machine. The plain plugins have no hooks.
- **Settings.** The `output_language` and `allow_concurrency` options are stored by Claude Code on your machine.

## Third parties

Anthropic processes your Claude Code conversations according to its own policies. See Anthropic's privacy policy for details. The author has no access to those conversations.

## Children

The plugins are developer tools and are not directed at children.

## Changes

Changes to this policy are made in this wiki page. The date above shows the last update.

## Contact

Open an issue at <https://github.com/su3-hokkaido/su3-claude-code-agents/issues>. See also [Support](Support).
