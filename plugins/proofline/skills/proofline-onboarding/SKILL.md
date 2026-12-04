---
name: proofline-onboarding
description: Set up Proofline using the brief from the Proofline CLI. Use for sign-up, GitHub App access or setup gaps.
allowed-tools: mcp__plugin_proofline_proofline__get_setup_status, mcp__plugin_proofline_proofline__list_setup_candidates, mcp__plugin_proofline_proofline__get_configuration, mcp__plugin_proofline_proofline__describe_operation, mcp__plugin_proofline_proofline__get_review
---

# Set up Proofline

Run `proofline init` and follow its output in this session. It signs the person
in, prints the GitHub App install address and waits while they install it, then
prints the setup brief. If the installer printed a full path and `proofline` is
not on `PATH`, run that binary. If the CLI is missing, give the person the install
command, then run `proofline init`:

```sh
curl -fsSL https://proofline.sh/cli | sh
```

If `proofline init` is an unknown command, update the CLI and run it again.

When `init` exits without the brief, act on its exit code:

- 2: the App was not installed in time. Ask the person to install it at the
  printed address, then run `proofline init` again.
- 3: sign-in was refused or this host cannot keep a sign-in. Relay the printed
  message and its address to the person.
- 4: Proofline could not be reached. Run `proofline init` again later.
