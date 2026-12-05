---
name: proofline-onboarding
description: Set up Proofline using the brief from the Proofline CLI. Use for sign-up, GitHub App access or setup gaps.
allowed-tools: mcp__plugin_proofline_proofline__get_setup_status, mcp__plugin_proofline_proofline__list_setup_candidates, mcp__plugin_proofline_proofline__get_configuration, mcp__plugin_proofline_proofline__describe_operation, mcp__plugin_proofline_proofline__get_review
---

# Set up Proofline

Run `proofline init` and follow its output in this session. It signs the person
in, names the next GitHub App step and waits for the installation to be recorded,
then prints the setup brief. If the installer printed a full path and `proofline` is
not on `PATH`, run that binary. If the CLI is missing, give the person the install
command, then run `proofline init`:

```sh
curl -fsSL https://proofline.sh/cli | sh
```

If `proofline init` is an unknown command, update the CLI and run it again.

When `init` exits without the brief, act on its exit code:

- 2: the installation was not recorded. Relay the last message from `init`.
  If the App needs installing, ask the person to install it at the printed
  address. For a pending request, ask a GitHub organization owner to approve it
  at the printed request link. If no link was printed, relay the fallback from
  `init`. After the install or approval, retry the same command, keeping the
  binary path and organization options. Do not reinstall the CLI.
- 3: sign-in was refused or this host cannot keep a sign-in. Relay the printed
  message and its address to the person.
- 4: Proofline could not be reached. Run `proofline init` again later.
