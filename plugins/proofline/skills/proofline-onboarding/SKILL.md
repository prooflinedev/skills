---
name: proofline-onboarding
description: Set up Proofline using the brief from the Proofline CLI. Use for sign-up, GitHub App access or setup gaps.
allowed-tools: mcp__plugin_proofline_proofline__get_setup_status, mcp__plugin_proofline_proofline__list_setup_candidates, mcp__plugin_proofline_proofline__get_configuration, mcp__plugin_proofline_proofline__describe_operation, mcp__plugin_proofline_proofline__get_review
---

# Set up Proofline

Run `proofline init` with any organization options the person gave, and follow
the setup ladder it prints. It signs in (Rung 0), waits for the GitHub App and
reports the first pull request review (Rung 1). Stop when it says
`Rung 1  First review: done.` unless the person asks for an optional rung.
Run every later command exactly as the ladder prints it: it carries the binary,
service and organization this session must keep. The pointer printed after the
ladder maps each step to its Proofline tool or command.

When `init` exits nonzero, relay its last message to the person: it names
the address and who acts next. Rerun the same command once that step is done.
`proofline init --help` lists the exit codes.

If `proofline` is missing or does not know `init`, install it with
`curl -fsSL https://proofline.sh/cli | sh` on macOS, Linux or WSL, and run the
`init` command the installer prints. On native Windows, follow the
[Windows installation steps](https://proofline.sh/docs/cli/#windows) and run
the extracted `proofline.exe` by its full path.

Report the GitHub App installed only when `init` prints
`The GitHub App is installed.`
