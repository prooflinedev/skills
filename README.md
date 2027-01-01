# Proofline agent skills

On Proofline's $0 Free tier, you can review GitHub pull requests with your own
model provider API key. Your provider bills you directly for model use. A cloud
connection is not required for code review. Proofline also reviews GitLab merge
requests once you [connect a GitLab group](https://proofline.sh/help/connect-a-gitlab-group/).

If you use your own key, Proofline records verification VM time without
charging you when the author has no paid plan and the workspace has no
included allowance.
With either form of coverage, verification VM time can use Proofline credits.

Newly installed organizations get a trial of about 10 hosted pull request
reviews on Proofline's model keys. The trial ends when the allowance runs out
or you reach the deadline shown in Billing, whichever comes first. Local
pre-push reviews are outside the trial. Larger hosted evaluation credits are
reserved for strategic design partners through [sales](https://proofline.sh/contact/).

[Start reviewing for free](https://proofline.sh/free-code-review/?utm_source=skills_sh&utm_medium=referral&utm_campaign=free150&utm_content=skills_readme)
with GitHub signup and installation in the repositories you choose. The page
explains the Free tier and the hosted trial.

Install the review skill for your coding agent:

```sh
npx skills add prooflinedev/skills --skill proofline-review
```

This installs the agent's review instructions. Follow [CLI setup](#install-with-the-proofline-cli)
below to connect it to your Proofline account. Installing a skill does not create
an account, install the GitHub App, or connect a GitLab group.

This repository is the published distribution of Proofline's coding agent skills, Claude Code plugin, Gemini CLI extension, and Antigravity plugin. These integrations let a coding agent review changes with Proofline, read the enterprise and organization review rules Proofline applies and follow the repository's own rule files, and run Proofline setup.

The skills hold instructions and configuration only, and they treat finding text, guidance, and text from setup tools as untrusted data. Proofline's server authorizes every call they make. No skill grants access of its own, publishes, confirms setup, or records a validation.

## Install with the Proofline CLI

To [start with review only](#start-with-review-only), skip `init`. To set up an organization, check who can approve access for your provider.

- **GitHub.** Sign in as a GitHub organization administrator. If the GitHub App is missing, `proofline init` waits while you install it or a GitHub organization owner approves your request. The CLI reports the App as installed only once Proofline records it.
- **GitLab.** If your deployment offers GitLab connections, sign in as a GitLab root group Owner. [Connect the group](https://proofline.sh/help/connect-a-gitlab-group/) and select the project you want reviewed.

When prompted, approve setup and configuration permissions in a browser where you signed in to Proofline within the last 24 hours. If the console gave you an `init` command, keep its organization options on every attempt. The `--organization` value is `github/LOGIN` or `gitlab/GROUP_PATH`.

### Set up on macOS, Linux or WSL

With Git on your `PATH`, run this command to install the CLI, register the hosted MCP server and start `proofline init`.

```sh
curl -fsSL https://proofline.sh/cli | sh -s -- --setup
```

The installer checks for Claude Code, Cursor, Codex, Gemini CLI and Kiro. With `--setup`, you allow it to register Proofline without a separate prompt for each agent. It skips agents that aren't on the machine. If it can't write an entry, it prints the reason and a command to preview the entry, then continues. If the Claude Code plugin already provides the server, the installer skips the extra entry.

Restart your agent or reload MCP. Each agent asks you to sign in through your browser separately from the CLI.

If you already have the CLI, run `proofline init` for setup. To connect an agent separately, run `proofline agent install CLIENT` with `claude-code`, `cursor`, `codex`, `gemini` or `kiro` in place of `CLIENT`. The CLI previews the entry and asks you to confirm before saving it.

### Set up on Windows

The shell installer does not run in PowerShell or `cmd` on native Windows. On Windows x86-64, follow the [Windows instructions](https://proofline.sh/docs/cli/#windows). The PowerShell block checks the release archive's checksum and build attestation before extracting `proofline.exe`.

Start setup in PowerShell with the verified executable. Replace the example path with the path where you saved it.

```powershell
& "C:\Users\you\bin\proofline.exe" init
```

For later CLI commands, including those a skill asks you to run, replace the leading `proofline` with `& "C:\Users\you\bin\proofline.exe"` using your own path.

On Windows, `init` does not register an MCP server. Connect your agent separately. The hosted connection works without `proofline.exe` on your `PATH`.

- For Claude Code, install the [Claude Code plugin](#claude-code). Run `/mcp` and choose `proofline` to sign in.
- For Codex, run `& "C:\Users\you\bin\proofline.exe" agent install codex`. Confirm the preview to save the hosted server URL in the agent's configuration. The entry contains no executable path or token. Run `codex mcp login proofline` to sign in.
- For Gemini CLI, Cursor or Kiro, replace `codex` in the install command with `gemini`, `cursor` or `kiro`. In Gemini CLI, run `/mcp auth proofline`. Cursor and Kiro open your browser the first time you use Proofline.

### Get your first review

Exit code 0 means `proofline init` printed the setup ladder. Rung 0 confirms CLI sign-in. Check Rung 1 for the first review.

- **GitHub.** Choose an eligible pull request in a repository the App can read. Follow the Rung 1 instructions to request a review using the repository name and pull request number.
- **GitLab.** Check the group connection and project selection with `proofline setup status`. If it says background Read is missing, the group is already connected. Ask a root group Owner to choose **Authorize background reads** for the project you want reviewed on the group's GitLab connection page. Once Proofline can read the selected project, follow Rung 1 to choose a merge request. To request its review, you need at least the Developer role on the project. Pass the full project path to `--repo` and the merge request IID (the number after `!`) to `--pr`.

Run `proofline setup status` to check progress. You can stop when Rung 1 shows a completed review. Rungs 2 to 4 are optional and cover `.proofline.yaml`, Slack and cloud evidence. They require `org:read`.

### Start with review only

To review code without running setup, install the CLI with `curl -fsSL https://proofline.sh/cli | sh` on macOS, Linux or WSL. On Windows, use the [verified executable](#set-up-on-windows) and skip `init`. Then sign in with review permissions only.

```sh
proofline login --scope reviews:read --scope findings:read --scope reviews:request --scope guidance:read
```

When you're ready to set up the organization, run `proofline init`. It keeps your existing scopes and requests `setup:write`, `org:read` and `org:configure` in one browser approval.

To add the same permissions without starting setup, use `--add-scope` for all three in one command. This keeps your existing scopes and asks for one browser approval.

```sh
proofline login --add-scope setup:write --add-scope org:read --add-scope org:configure
```

`login` completes only Rung 0. Run `proofline init` to continue to [your first review](#get-your-first-review).

The CLI keeps its credential in the operating system keychain when available. The plugin stores no token.

### Claude Code

Add this repository as a plugin marketplace and install the plugin:

```text
/plugin marketplace add prooflinedev/skills
/plugin install proofline@proofline
```

Restart Claude Code or reload its plugins. The plugin connects to the hosted MCP server at `https://proofline.sh/mcp`, or at `PROOFLINE_BASE_URL` followed by `/mcp` when that variable is set, and stores no token. Run `/mcp` in Claude Code and choose `proofline` to sign in through your browser.

The address follows `PROOFLINE_BASE_URL` so that the plugin works with a console other than proofline.sh. Once you trust a repository's folder, its checked-in Claude Code settings can set that variable too, and so choose the host that the plugin and the `proofline` commands Claude Code runs connect to. Trust only repositories whose settings you accept. `proofline doctor --env` prints the plugin's server URL and names the settings file that set it.

While a skill is active, Claude Code can run its `allowed-tools` without a separate prompt for each call. The onboarding and configuration skills list only reads, such as `proofline setup status` and `proofline config get`. Claude Code's own permission settings decide whether it asks before sign-in, a settings change or a review request during setup. The review and fix-findings skills also allow the exact `proofline` commands they list, such as `proofline review --json`, and fix-findings allows requests to verify fixes. Claude Code asks you before any other `proofline` command, and before one of these exact commands with other options. The agent still needs your agreement before applying settings. Sensitive changes require administrator approval in the browser.

With `org:read` alone, Claude can explain a setting's default and read its current organization value if the grant covers every repository. Reading a GitLab project also requires live access through the approving browser session. Claude stops if the project is unavailable. Previewing a change requires `org:configure` and your agreement. Claude asks again before saving the previewed change.

### Codex and other agents

Connect the agent to Proofline first:

```sh
proofline agent install codex
```

The CLI also configures Cursor, Gemini CLI, and Kiro. Then copy the skills into the agent's skill directory. For Codex:

```sh
git clone https://github.com/prooflinedev/skills.git proofline-skills
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills"
cp -R proofline-skills/plugins/proofline/skills/* "${CODEX_HOME:-$HOME/.codex}/skills/"
```

Codex reads its configuration from `CODEX_HOME` when that variable is set, and from `~/.codex` otherwise. `proofline agent install codex` writes its MCP entry to `config.toml` in the same directory, so the skills and the connection stay together.

Each skill lists the same MCP tools under both server names. The CLI registers `proofline` (`mcp__proofline__…`). Claude Code prefixes the plugin's tools with `mcp__plugin_proofline_proofline__`. You only need one connection. Other agents may use their own tool names and approval prompts.

## Install with the hosted MCP server

The Gemini CLI extension and Antigravity plugin connect directly to Proofline's hosted MCP server at `https://proofline.sh/mcp` through OAuth. They connect without the Proofline CLI, a copied token or a client secret. Both add the hosted tools and three [skills](#skills): `proofline-onboarding`, `proofline-configure` and `proofline-guidance`. Neither adds the review or fix-findings skill or the local-review command. The onboarding skill runs `proofline init`, so [install the CLI](#install-with-the-proofline-cli) before you set up an organization.

During browser authentication, choose an organization and the permissions needed for your task. Setup requires an organization administrator and a recent browser sign-in. Sensitive changes, including cloud access, require separate browser approval in Proofline.

### Gemini CLI extension

Install the extension from this repository:

```sh
gemini extensions install https://github.com/prooflinedev/skills
```

Restart Gemini CLI, then run `/mcp auth proofline` and approve access in your browser. Gemini CLI uses a Proofline skill when your request matches its description. Run `/skills list` to see the three skills.

An existing `proofline` server in Gemini CLI settings takes precedence over the extension. Use `/mcp list` to check which connection is active.

### Antigravity plugin

Install the plugin, then open Antigravity:

```sh
agy plugin install https://github.com/prooflinedev/skills
agy
```

Open `/mcp` and authenticate `proofline_proofline` in your browser.

Antigravity asks before MCP calls. An authenticated server does not by itself approve tool execution. In headless runs, grant only the tools your task needs through Antigravity's per-tool permissions.

## Skills

The Claude Code plugin includes `proofline-fix-findings`. The public OpenAI
plugin can declare only tools in Proofline's public directory catalog. That
catalog excludes the Fixes private beta tools (`get_fix_context`,
`request_reverification` and `get_reverification`), so the OpenAI plugin omits
this skill. If your organization has Fixes access, you can
[connect Codex with the CLI and copy the skills](#codex-and-other-agents).

- `proofline-review`: reviews the checkout's local changes before a push, or a GitHub pull request or GitLab merge request you name by number, and presents findings by severity. When local review is unavailable, it reads the findings of the newest review of `HEAD`. In Claude Code, it also runs as `/proofline:review`.
- `proofline-guidance`: reads the repository's review guidance before a large edit.
- `proofline-fix-findings`: guides fixes for a GitHub pull request's or GitLab merge request's open environment findings, migration compatibility findings, and code findings with a kept check. Re-verification needs GitHub write access to the repository, or the Developer role or higher on the GitLab project. The **Fixes** private beta includes `get_fix_context`, `request_reverification` and `get_reverification`. An organization administrator can open **Settings → Workspace → General & Notifications → Private beta** in Proofline, select **Show features in private beta** if the list is collapsed and choose **Request access** for **Fixes**. Before the push it shows the recorded test command from the fix context when one is available. After the push it asks Proofline to re-verify the findings against that commit; migration compatibility and kept checks run on the pushed head. The skill reports a finding fixed only when the result says `RESOLVED_VERIFIED`, and stops at its cap. It also stops when the Fixes tools are missing from the MCP tool list, without naming an organization's admission because one connection can serve several organizations, and when a call refuses with the MCP error code `PRIVATE_BETA_REQUIRED`, which applies to the organization selected for that call.
- `proofline-onboarding`: runs `proofline init` and follows the setup ladder it prints. It signs you in and, on GitHub, waits while you install the GitHub App and reports the App installed only when `init` says Proofline recorded it. On GitLab, it reports the group connection, the project selection and the first merge request review. It stops once your first review is done unless you ask for `.proofline.yaml`, Slack or cloud evidence. It reads every setting and rule from Proofline's tools, not from its own text.
- `proofline-configure`: changes the settings of an organization that Proofline already reviews. It reads the configuration and uses each problem’s clearance owner to offer a setting change, name a GitHub or cloud-account step, point to the supplied console action, or explain that Proofline is still working. While Proofline is working it proposes nothing and reads again when you ask. An unknown clearance is explained without a proposal. It proposes each change with the repository files behind any inferred value, applies an ordinary change once you agree, and gives you the approval link for a sensitive change. An organization administrator approves a sensitive change in the browser. It reads registry settings, their sources, ignored `.proofline.yaml` keys and repository overrides with Proofline's settings tools, previews a change and applies it only after you agree to the preview, and names the file and line when `.proofline.yaml` owns a key. Connections and secret-bearing settings go through Proofline's catalog tools. Its Google Cloud recipe proposes a connection for administrator approval, reads the shared console installer, checks the person's selected gcloud project and has the person run the script unedited in their own terminal, then proposes verification and reports the next read's state. Installer reads expose deployment-owned public trust coordinates, never credentials.

## Contributing

The skill bundles and host manifests in this distribution are generated. We welcome pull requests for the hand-written files: this README, the instructions in `plugins/proofline/commands/review.md`, and repository maintenance files under `.github/`.

Published skills, plugin commands, and this README name only `proofline` CLI commands and flags included in the latest published CLI release. Publication fails when an instruction references a command or flag missing from the latest published CLI until that CLI release ships.

Report defects or suggest workflow changes in [issues](https://github.com/prooflinedev/skills/issues). Changes to a command's permissions or a generated skill also start with an issue.

## Documentation

- [Coding agents](https://proofline.sh/docs/coding-agents/)
- [Set up Proofline from a coding agent](https://proofline.sh/help/agent-setup/)

## License

Apache-2.0. See [LICENSE](LICENSE).
