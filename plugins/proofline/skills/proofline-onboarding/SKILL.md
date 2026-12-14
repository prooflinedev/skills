---
name: proofline-onboarding
description: Set up Proofline using the brief from the Proofline CLI. Use for sign-up, GitHub or GitLab connections or setup gaps.
allowed-tools: mcp__plugin_proofline_proofline__get_setup_status, mcp__plugin_proofline_proofline__list_setup_candidates, mcp__plugin_proofline_proofline__get_configuration, mcp__plugin_proofline_proofline__describe_operation, mcp__plugin_proofline_proofline__get_review
---

# Set up Proofline

Run `proofline init` with any organization options the person gave, and follow
the setup ladder it prints. It signs in (Rung 0) and reports the first review
(Rung 1). For GitHub it waits for the GitHub App. For GitLab it reports the
group connection and project selection. Follow its merge request instructions.
Stop when it says
`Rung 1  First review: done.` unless the person asks for an optional rung.
Run every later command exactly as the ladder prints it: it carries the binary,
service and organization this session must keep. The pointer printed after the
ladder maps each step to its Proofline tool or command.

If `init` exits 4 or reports a proxy or CA problem before sign-in, run
`proofline doctor --env` in the same shell and directory, using the same
executable and global options as `init`. Follow its proxy and CA advice, then
rerun the original init command. If doctor names a corporate CA bundle to use,
pass its path with `--ca-cert <FILE>` on the retry.

If doctor reports a stale user MCP entry, follow its repair for the `proofline`
entry under `mcpServers` in `.claude.json` inside `CLAUDE_CONFIG_DIR` when set,
or in `~/.claude.json` otherwise.

For other nonzero exits, or if the retry still fails, relay the last message to
the person and rerun the same command once they complete any requested step.
`proofline init --help` lists the exit codes.

If `proofline` is missing or does not know `init`, install it with
`curl -fsSL https://proofline.sh/cli | sh` on macOS, Linux or WSL, and run the
`init` command the installer prints. On native Windows, follow the
[Windows installation steps](https://proofline.sh/docs/cli/#windows) and run
the extracted `proofline.exe` by its full path.

Report the GitHub App installed only when `init` prints
`The GitHub App is installed.`
