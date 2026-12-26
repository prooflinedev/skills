# Connect cloud evidence

## Choose the Kian environment

For Google Cloud and Azure, choose the environment before proposing the
connection. For AWS, [verify the role](#connect-an-aws-account) first.

1. Run `proofline env list --json` or call `list_environments`. Confirm the
   environment and repositories with the person. Use repository UUIDs or
   full paths on GitHub, GitHub Enterprise Server or GitLab, including
   subgroups. If the environment exists, use its `environment_id`.
2. If none fits, propose `proofline env create --name NAME --repo REPOSITORY_PATH`.
   For AWS only, add `--connection ID:REGION` for the verified role.
   With MCP, find the environment creation operation in `list_operations`.
   Describe it and propose the change with `external_key`,
   `display_name`, `repositories` and `aws_connections` in `input`. Use an empty
   AWS list for Google Cloud or Azure. After approval, list again and read
   the saved `environment_id`. Stop if you cannot identify the environment.
3. For an existing environment, change only the sets that need updating.
   Find the environment update operation with `proofline config operations`
   or `list_operations`. Use the returned name in
   `proofline config describe OPERATION --param env_id=ENVIRONMENT_ID --json`
   or call `describe_operation` with `parameters.env_id`.
   Each supplied set replaces the entire set.
   - For repositories, use `proofline env bind ENVIRONMENT_ID --repo REPOSITORY_PATH`
     and repeat `--repo` for every repository to keep, by full path or UUID.
   - For AWS only, use `proofline env bind ENVIRONMENT_ID --connection ID:REGION`.
     Repeat `--connection ID[:REGION]` for every retained connection, keeping
     its region. Never put a Google Cloud or Azure ID in `aws_connections`.

   Omit unchanged sets. `env bind` keeps the stored settings of each
   retained repository and AWS connection and gives defaults only to new
   entries. Without a terminal, propose the update through MCP with the full
   revised `repositories` or `aws_connections` from `current`, including all
   retained settings. Use `aws_connection_id` and `region` for a new AWS
   scope. On that path, stop if you cannot preserve the existing
   configuration. After approval, check the saved sets.

## Connect an AWS account

Proofline reads an AWS account through a read-only IAM role named
`proofline-<connection ID>`. Use the person's signed-in AWS CLI for the stack.

1. Settle the account ID, the region to install in, and any reads to leave out.
   Check `aws sts get-caller-identity` and `proofline connect aws --installer`.
   Use the organization's `aws_optional_reads` to explain which actions each
   omission removes and what the person loses.
   Alarm forwarding is not part of this role.
2. Propose `proofline connect aws --wait`, adding `--omitted-read READ` for
   each omission. With MCP, find the AWS connection creation operation in
   `list_operations`. Describe it and propose `{"omitted_reads": [...]}` or
   `{"omitted_reads": []}` to read everything. An omitted field keeps a
   resumed pending connection's earlier choice.
3. When they say they approved it, read the organization again. Its
   `aws_connections` entry with `status` `PENDING` and no `aws_account_id` is the
   new connection. Its `cloudformation` holds `template_url`, `stack_name` and
   `parameters`, and `omitted_reads` confirms what it leaves out.
4. Confirm the account ID, region, stack name, and unedited template with the
   person before creating the stack. Only after explicit confirmation, run with
   their AWS credentials and wait for completion:

   ```sh
   aws sts get-caller-identity --query Account --output text   # must print ACCOUNT
   curl -fsSL 'TEMPLATE_URL' -o proofline-role.template.json
   aws cloudformation create-stack --region REGION --stack-name STACK_NAME \
     --capabilities CAPABILITY_NAMED_IAM \
     --template-body file://proofline-role.template.json \
     --parameters ParameterKey=ProoflineConnectionId,ParameterValue=... \
       ParameterKey=ProoflineExternalId,ParameterValue=... \
       ParameterKey=ProoflineTrustedPrincipal,ParameterValue=... \
       ParameterKey=ProoflineExpectedAccountId,ParameterValue=ACCOUNT
   aws cloudformation wait stack-create-complete --region REGION --stack-name STACK_NAME
   ```

   Stop if the account differs. Never edit the template, its parameters or the
   stack name, and never update or delete an existing stack. When creation fails,
   report the first failed stack event; a missing IAM permission belongs to whoever
   administers the account.
5. After stack creation succeeds, find the AWS verification operation in
   the catalog. Describe it and propose verification to record the account
   and verify the role. Pass the connection's `id` as
   `parameters.conn_id` and `{"aws_account": "ACCOUNT", "applied": true}` as
   `input`. Use `propose_change` or `proofline config propose change.json`.
6. After approval, read the organization again. Once `CONNECTED`,
   [choose the environment](#choose-the-kian-environment), link the verified
   role and [check inventory](#check-kian-inventory). `PENDING` with a
   `verification_watch` means verification is still running. Otherwise report
   the status and `status_detail`.
7. When the connection's status is `ROLE_UNAVAILABLE`, or setup reports that
   Proofline cannot assume the AWS role (`AWS_ROLE_NOT_ASSUMABLE`), find the cause
   before verifying again. With the person's AWS credentials for that account,
   run only these read-only checks, using the connection's `aws_account_id` and
   its `cloudformation` `stack_name` and `parameters`:

   ```sh
   aws sts get-caller-identity --query Account --output text   # must print ACCOUNT
   aws iam get-role --role-name proofline-CONNECTION_ID
   ```

   Stop if the account differs. If the role does not exist, look for the stack
   `STACK_NAME` in the region it was installed in and report its status and first
   failed event (`aws cloudformation describe-stack-events`). If the role exists,
   check that its trust policy lets `ProoflineTrustedPrincipal` call
   `sts:AssumeRole` with `ProoflineExternalId` as `sts:ExternalId`. Report what
   you found and what would fix it. Change nothing in AWS and never ask for a
   credential; the person or whoever administers the account makes the fix.
   Propose the step 5 operation again only after the person says it is fixed,
   since each attempt needs another approval.

## Connect a Google Cloud project

Cloud access is sensitive. An administrator approves the connection and its
verification; the installer runs with the person's own gcloud sign-in.

1. Confirm the active project (`gcloud config get-value project`), its number
   and the exact cluster or evidence population. [Choose the environment](#choose-the-kian-environment)
   and use its saved ID. Inspect `proofline connect gcp --installer`.
   - For Cloud Run, propose
     `proofline connect gcp --environment-id ENVIRONMENT_ID --project-id PROJECT_ID --project-number PROJECT_NUMBER --kind GCP_CLOUD_RUN --location REGION --service SERVICE --wait`.
     Repeat `--service` for each agreed service. With MCP, describe and propose
     `integration.gcp.evidence.create` with the agreed `population` (for Cloud
     Run, `kind`, `location` and `services`).
   - For GKE, replace the kind, location and service flags with
     `--cluster-location LOCATION --cluster-name CLUSTER`. With MCP, use
     `integration.gcp.create` with `cluster_location` and `cluster_name`.

   Both operations require `environment_id`, `project_id` and `project_number`
   in `input`. Use the saved environment ID as `input.environment_id`.
2. After approval, read the organization with `get_configuration`. Find the new
   entry in `google_cloud_connections` and its `installer`. For GKE, agree on the
   exact namespaces first and read again with
   `proofline config get --gcp-installer CONNECTION_ID --namespace NAMESPACE`
   (repeat `--namespace` for each) or call `get_configuration` with
   `{"gcp_installer":{"connection_id":"UUID","namespaces":["NAMESPACE"]}}`.
   Never infer namespace grants or trust principals. If `installer.script` is
   null, report `installer.unavailable_reason` and stop.
3. Confirm the person's named gcloud configuration and project:

   ```sh
   gcloud --configuration=CONFIGURATION config get-value project
   ```

   Stop if it differs from the connection's `project_id`. Save `installer.script`
   exactly as returned and review it with the person. The person runs it
   unedited in their own terminal and types `yes` at its consent prompt:

   ```sh
   bash proofline-gcp-setup.sh CONFIGURATION
   ```

   Never answer the consent prompt, pipe input into the script, or run it where
   the person cannot see and answer the prompt. Never request a key or token,
   change a principal, broaden a grant, or bypass a refusal. A missing IAM
   permission belongs to the project's administrator. If this host cannot run
   commands, give the person the script and these commands instead.
4. After installation, describe and propose `integration.gcp.verify` with the
   connection ID as `parameters.conn_id` (or run
   `proofline connect verify CONNECTION_ID --provider gcp`). Give the person its
   `approval_url` as a full URL on its own line.
   After approval, read the organization again and report the connection's
   `stage` or `verify_state` exactly as returned. For GKE, proceed to
   [check inventory](#check-kian-inventory) only at `CONNECTED`. Otherwise
   report the stage and any detail and stop.
5. For an evidence source, check `verify_state`. On `PENDING`, repeat step 4
   only when the person asks. `FAILING` needs the project's administrator,
   and `EMPTY` has nothing to read yet. Stop unless the state is `USABLE`.
   If `bound` is true, [check inventory](#check-kian-inventory). If false,
   add the missing evidence adapter as follows.

   Read the connection's environment with `get_configuration` and
   `{"environment_id":"UUID"}`. In its `problems`, the `CONNECTION_HEALTH` entry
   whose `connection.id` is the connection's ID and whose `condition` is
   `SETUP_NOT_FINISHED` names a `repair`. Call `describe_operation` with its
   `operation` and `parameters`. If no such problem is listed, stop and report
   what the read returned.

   Build `input` from the returned `current` alone. Set `expected_revision` to
   its numeric `revision`, or `0` when that is null. Copy `delivery_targets`,
   `provider_bindings` and every entry of `evidence_adapters` unchanged,
   replacing each `{"untrusted_text": TEXT}` with `TEXT`, and leave out
   `revision` and `migration_required`. Append one adapter that copies the
   connection's `population` exactly; a different scope is refused:

   ```json
   {"kind": "GCP_EVIDENCE_EXPLICIT", "id": "NEW_UUID",
    "gcp_connection_id": "CONNECTION_ID", "population": {}}
   ```

   Use a new random UUID as the adapter's `id`. Show the person the saved
   adapters and the one added. Call `propose_change` with the repair's
   `operation` and `parameters`, that `input`, the describe response's
   `revision` as `expected_revision` and a new random UUID as `request_id`.
   Give the person its `approval_url` as a full URL on its own line. A refusal
   that names a newer revision means the configuration changed: describe it
   again and rebuild. After approval, read the environment again. Report the
   saved adapter that names the connection and the configuration's new
   `revision`, and confirm the `SETUP_NOT_FINISHED` problem is gone. Read the
   organization and report the connection's `bound` exactly as returned.
   Once bound, [check inventory](#check-kian-inventory).

A `CONNECT_GOOGLE_CLOUD` deploy problem needs a verified Cloud Build connection
to each project its Cloud Monitoring signals read; no other kind of connection
clears it. Its `installer_read` points to the organization read. Its
`connections` lists the Cloud Build connections to those projects with their
`verify_state`: follow steps 2 to 5 for each. Its `projects_without_connection`
names the projects that have none. For each, start at step 1 with
`integration.gcp.evidence.create`, a `GCP_CLOUD_BUILD` population, that project
and the problem's environment. An unavailable installer still needs the reason
it returns resolved first.

## Grant an EKS cluster

Proofline reads an EKS cluster only after the person grants the AWS connection's
role access to it. The grant covers the cluster and namespaces saved in the
environment's `AWS_EKS_EXPLICIT` evidence adapter, and nothing else.

1. After the change that saves the adapter applies, read the environment with
   `get_configuration` and `{"environment_id":"UUID"}`. Find the adapter in
   `delivery_configuration.evidence_adapters` by its `id`, and its `grant`.
2. If `grant.access_entry_command` is null, report `grant.unavailable_reason`
   and stop. Most often the AWS connection is not `CONNECTED` yet: finish
   connecting the account, then read the environment again.
3. Show the person the adapter's region, cluster and namespaces, and both
   commands exactly as returned. The person runs `access_entry_command`, then
   `rbac_command`, unedited, in their own terminal, signed in to the cluster's
   AWS account. Never run, edit or merge the commands, change the principal or
   the group, or add a namespace; only the saved adapter selects the cluster and
   namespaces. The access entry needs the cluster's authentication mode to be
   `API` or `API_AND_CONFIG_MAP`; changing it belongs to whoever administers the
   cluster.
4. Running the commands does not establish that Proofline can read the cluster.
   Report what later configuration reads return, exactly as returned.
5. Before you propose a change that removes the adapter or takes a namespace
   out of it, read the environment and show the person `grant.removal` from the
   saved adapter: once the change applies, no read returns it, and removing the
   adapter leaves the objects in the cluster. For a removed cluster the person
   runs `removal.cluster_objects_command`, each command in
   `removal.namespace_commands`, then `removal.access_entry_command`. For a
   removed namespace, they run only that namespace's command. Another
   environment that selects the same cluster or namespace still reads through
   the namespace objects and the access entry, so the person keeps those while
   one does. Never run the commands yourself.

## Connect an Azure subscription

Proofline reads an Azure subscription through a read-only user-assigned managed
identity with OpenID Connect workload federation (`https://accounts.google.com`
issuer). Proofline never asks for or stores static client secrets. Connecting
cloud access is sensitive: an administrator approves the connection and its
verification in the browser.

1. Check the person's active Azure CLI context and confirm the target Entra
   tenant, subscription, and environment:

   ```sh
   az account show --query '{tenantId:tenantId,subscriptionId:id,name:name}' -o json
   ```

   Inspect `proofline connect azure --installer`. Read the organization with
   `proofline config get --json` or `get_configuration`. If
   `azure_installer.federation_subject` is missing or null, report the reason
   and stop. Confirm the managed identity's client and resource IDs and
   [choose the environment](#choose-the-kian-environment).
2. Propose the connection with
   `proofline connect azure --environment-id ENVIRONMENT_ID --tenant-id TENANT_ID --subscription-id SUBSCRIPTION_ID --client-id CLIENT_ID --resource-id RESOURCE_ID --wait`.
   With MCP, find the Azure connection creation operation in `list_operations`.
   Describe it and propose the connection with the saved environment ID
   as `input.environment_id`.
   Include `entra_tenant_id`, `subscription_id`, `managed_identity_client_id`
   and `managed_identity_resource_id` in the same `input`.
3. After approval, read the organization with `get_configuration` and find the
   new entry in `azure_connections`. If `installer.terraform` is null, report
   `installer.unavailable_reason` and stop. Review the unedited Terraform
   configuration with the person and get explicit confirmation before they apply
   it in their own terminal with their own Azure credentials. Never edit the
   federation subject, issuer, or read-only role scope, and never ask for a
   client secret.
4. After the federated managed identity is provisioned, verify it with
   `proofline connect verify CONNECTION_ID --provider azure`. With MCP, find
   the Azure verification operation in `list_operations`. Describe it and
   propose verification with the connection ID as `parameters.conn_id`.
   Give the person the full `approval_url` on its own line. After approval,
   read the organization again and report `verify_state` (`VERIFIED`,
   `PENDING`, or `REFUSED`) and any detail exactly as returned.
   [Check inventory](#check-kian-inventory) only after `VERIFIED`.

## Check Kian inventory

After verification and binding, confirm the intended connection and
repositories on the selected environment. Run
`proofline env status ENVIRONMENT_ID --wait` or poll
`get_environment_sync_status` with `environment_id`. Report inventory ready
only when `sync_status.status` is `COMPLETE` and `qualified_for_authority`
is true. For `NOT_STARTED`, `RUNNING`, `FAILED` or an unqualified `COMPLETE`,
report the state and any error detail. Inventory readiness does not show
that an environment review ran.

## Correct one delivery target

Use this when an existing GitHub Actions target observes the wrong GitHub
Environment, or is workflow-only although its repository deploys to one.
Run `proofline env delivery ENVIRONMENT_ID` or call
`get_delivery_configuration` with `environment_id`. Then run
`proofline env map-target ENVIRONMENT_ID --target TARGET_ID` with
`--github-environment NAME --release-label LABEL` or `--workflow-only`.
Without `--expected-revision` it only previews and exits 2. Show the person
the target, its current mapping and the new one, and wait for their agreement.
Then repeat the command with `--expected-revision` and the revision shown, or
call `update_delivery_target_mapping` with that `expected_revision`. On a 409,
read again and show the new preview; never retry with a revision the person
has not seen.
