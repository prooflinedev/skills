---
name: proofline-onboarding
description: Set up Proofline using the brief from the Proofline CLI. Use for sign-up, GitHub or GitLab connections, setup gaps, or optional cloud and Kian environment setup.
allowed-tools: Bash(proofline:*) mcp__proofline__get_setup_status mcp__proofline__list_setup_candidates mcp__proofline__request_review mcp__proofline__get_review mcp__proofline__get_configuration mcp__proofline__list_operations mcp__proofline__describe_operation mcp__proofline__get_config mcp__proofline__get_config_schema mcp__proofline__list_config_overrides mcp__proofline__plan_config mcp__proofline__apply_config mcp__proofline__validate_repo_config mcp__proofline__propose_change mcp__proofline__apply_change mcp__proofline__list_environments mcp__proofline__get_environment_sync_status mcp__proofline__list_organizations mcp__plugin_proofline_proofline__get_setup_status mcp__plugin_proofline_proofline__list_setup_candidates mcp__plugin_proofline_proofline__request_review mcp__plugin_proofline_proofline__get_review mcp__plugin_proofline_proofline__get_configuration mcp__plugin_proofline_proofline__list_operations mcp__plugin_proofline_proofline__describe_operation mcp__plugin_proofline_proofline__get_config mcp__plugin_proofline_proofline__get_config_schema mcp__plugin_proofline_proofline__list_config_overrides mcp__plugin_proofline_proofline__plan_config mcp__plugin_proofline_proofline__apply_config mcp__plugin_proofline_proofline__validate_repo_config mcp__plugin_proofline_proofline__propose_change mcp__plugin_proofline_proofline__apply_change mcp__plugin_proofline_proofline__list_environments mcp__plugin_proofline_proofline__get_environment_sync_status mcp__plugin_proofline_proofline__list_organizations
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

Ask the person before requesting a review. For settings and connections,
follow `proofline-configure` to preview changes, confirm the target and
get the person's agreement before applying anything. Tool permissions
do not replace those confirmations or browser approval.

If `init` prints a `doctor --env` command on standard error, either before
sign-in or on a `hint:` line after the network or a proxy stopped sign-in, run
that command exactly as printed, in the same shell and directory. It already
names the executable, service and CA bundle to use. Add no options it leaves
out: a command with `--offline` omits a service address that `init` rejected,
so keep it offline.

Apply the fixes `doctor` reports for this agent, then retry the original `init` command once.
Keep its organization options and sign-in mode, such as `--no-browser`, and
change only what the fixes name: correct `--base-url`, or pass
`--ca-cert <FILE>` when `doctor` names a CA bundle to use. If `init` exits 0
after printing a fix for this agent, apply that fix without rerunning `init`
or signing in again.

If `doctor` reports a stale Claude Code MCP entry, follow its repair only
when setting up Claude Code. For another agent, leave Claude Code's
configuration alone. If that agent's Proofline connection needs repair,
run `proofline agent install --help` to find its target. Show the person
the preview from `proofline agent install TARGET --print` and ask before
running `proofline agent install TARGET`.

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

## Optional Rung 4: Cloud evidence and Kian environments

Rung 1 is enough for a first review. Start Rung 4 only on request. Follow
`proofline-configure` for the provider's installer and approval steps. Check
the local account, project or subscription with the person first. Never ask
for credentials. Give each `approval_url` to an administrator on its own line.
Wait for approval and read back the change before continuing. Stop if the
installer is unavailable. Review it unedited and get explicit confirmation
before any cloud change.

- **AWS.** Propose the connection with `proofline connect aws --wait`. After
  approval, read the CloudFormation parameters, install the stack and wait
  for it to finish. Propose recording the account and verifying the role.
  Once `CONNECTED`, use `proofline env list` to choose an environment to bind
  or create one with the role. Only AWS takes `--connection ID[:REGION]`.
- **Google Cloud and Azure.** Run `proofline env list --json` first. Choose the
  intended environment or propose
  `proofline env create --name NAME --repo REPOSITORY_PATH`. Use the full
  path, including any GitLab subgroups (for example, `group/subgroup/project`).
  After approval, list again and take the saved `environment_id`. Pass it to
  `proofline connect gcp --environment-id ENVIRONMENT_ID` or
  `proofline connect azure --environment-id ENVIRONMENT_ID` with
  the remaining provider inputs and `--wait` from
  `proofline-configure`. After approval, read the connection's installer.
  The person runs the Google Cloud script or applies the Azure Terraform
  before you propose verification. Check any required evidence binding.

Before `proofline env bind`, read the current configuration. Each supplied
set replaces its members. Include every repository or AWS connection to keep
and omit unchanged sets. A repository listed again keeps its participation,
environment names and `workflow_only` value. New GitHub repositories join as
`DELIVERY` with `workflow_only: true`. New GitLab projects join as `CODE_ONLY`
with `workflow_only: false`. Each retained AWS connection keeps its ECS, ECR
and RDS scopes. Restate each region to keep with `--connection ID:REGION`.

Run `proofline env status ENVIRONMENT_ID --wait` for that environment. Report
inventory ready only on a qualified `COMPLETE` receipt
(`qualified_for_authority: true`). Otherwise report the returned state.
Inventory readiness does not establish that an environment review ran.

## Optional Rung 4 without a terminal

On request, call `list_organizations`. When it returns several
organizations, ask the person which one to use; never pick one yourself. Pass
that `organization_id` on every call and every reread. When a tool refuses
with `ORGANIZATION_REQUIRED`, call `list_organizations` and ask the person.

Call `list_environments` in the chosen organization. Follow
`proofline-configure` for changes. For Google Cloud or Azure, choose
an existing environment or propose a new one through the catalog. For a new
environment, wait for browser approval and list environments again. Pass
the saved ID as `input.environment_id` in the provider
proposal. Wait for browser approval of each change. Review the unedited
installer with the person and get explicit confirmation before they run it
in their own terminal. After installation, propose verification. For AWS,
link the role to the environment only once `CONNECTED`. If a tool or installer
is unavailable, stop and report what is missing. Never ask for credentials
or sign-in output.

Call `get_environment_sync_status` with `environment_id`. Only `COMPLETE`
with `qualified_for_authority: true` means inventory is ready. This does
not show that an environment review ran.

To report Rung 4, read `get_setup_status` with the same `organization_id`
and find the `cloud_evidence` entry in `rungs`. Report Rung 4 complete only
when its `state` is `complete`, whatever one environment's sync status says.
`in_progress` means a connection or inventory sync is underway,
`attention_required` that a cloud connection needs attention, and
`not_started` that Proofline has no record of a connection. If the entry is
missing, report Rung 4 as unknown.
