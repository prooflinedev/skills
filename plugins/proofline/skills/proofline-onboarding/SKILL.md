---
name: proofline-onboarding
description: Set up Proofline using the brief from the Proofline CLI. Use for sign-up, GitHub App access or setup gaps.
allowed-tools: mcp__plugin_proofline_proofline__get_setup_status, mcp__plugin_proofline_proofline__list_setup_candidates, mcp__plugin_proofline_proofline__get_configuration, mcp__plugin_proofline_proofline__describe_operation, mcp__plugin_proofline_proofline__get_review
---

# Set up Proofline

Run `proofline init` and follow its output in this session. It signs the person
in, names the next GitHub App step and waits for the installation to be recorded.
Keep any organization options the person gave on every later run of `init`.

If `proofline` is missing, or `proofline init` is an unknown command, install or
update the CLI in this session. Check for an unknown command before reading the
exit code: an older CLI also exits 2 then.

On macOS, Linux or WSL, run the installer. It installs or updates the CLI.

```sh
curl -fsSL https://proofline.sh/cli | sh
```

Read the installer's output before running anything else. When it says the
install directory is not on `PATH`, or that an earlier `proofline` comes before
the installed CLI on `PATH`, plain `proofline` would run no CLI or the old one.
The installer then prints the `init` command with the installed binary's full
path. Run it with any organization options, and use that full path for every
later `proofline` command in this session: the `init` retries below and the
commands in the brief. Otherwise run `proofline init` again.

The installer does not run on native Windows, in PowerShell or `cmd`. There,
follow the [Windows installation steps](https://proofline.sh/docs/cli/#windows)
with the latest release tag: they download the x86-64 archive and extract
`proofline.exe` only after its checksum and build attestation pass. They need
the GitHub CLI signed in; if `gh auth status` fails, ask the person to run
`gh auth login`. Then run the extracted executable by its full path with any
organization options, as in `& "C:\path\to\proofline.exe" init`, and use that
path for every later `proofline` command in this session: the `init` retries
below and the commands in the brief.

When `init` exits 0, Proofline has recorded the installation. If the output is
the setup brief, which starts with `# Proofline setup brief`, follow it. Earlier
CLI releases always print the brief. If it is a short summary instead, which
starts with `Signed in to Proofline organization` and lists setup gaps and next
commands, run `proofline setup guide` with the same binary path and no
organization option, and follow the brief it prints. It needs no sign-in. Only
`init` takes `--organization`; `setup guide` and the brief's commands refuse it.
The summary names the organization's ID. On the brief's commands, use the global
`--org ID` with that ID, as in `proofline --org ID setup status`, or no
organization option.

When `init` exits with another code, act on it:

- 2: the installation was not recorded. Relay the last message from `init`.
  If the App needs installing, ask the person to install it at the printed
  address. For a pending request, ask a GitHub organization owner to approve it
  at the printed request link. If no link was printed, relay the fallback from
  `init`. After the install or approval, retry the same command, keeping the
  binary path and organization options. Do not reinstall the CLI.
- 3: sign-in was refused or this host cannot keep a sign-in. Relay the printed
  message and its address to the person.
- 4: Proofline could not be reached. Run the same command again later.
