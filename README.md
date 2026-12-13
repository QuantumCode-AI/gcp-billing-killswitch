# GCP Billing Killswitch

A Pub/Sub-triggered Python Cloud Function that can unlink billing from a Google Cloud project. It accepts Cloud Monitoring incidents for API request spikes and Cloud Billing budget notifications. One deployment can receive alerts for several projects on the same billing account.

Unlinking billing can interrupt services and affect resources. Alert delivery takes time, and charges already incurred still apply. Use a separate host project so the function can keep receiving alerts if billing is unlinked from a protected project.

## How it works

| Source | What the function handles |
|---|---|
| Cloud Monitoring | An open incident carrying a project ID. The policy created by the script evaluates an API request rate using a five-minute alignment period by default. |
| Cloud Billing | A message whose `costAmount` has reached `budgetAmount` and whose attributes include `billing.googleapis.com/ProjectId`. Verify that the budget notifications used in your deployment carry that attribute. |

Both sources publish to the `billing-alerts` topic in the host project. The function reads the project ID from the message and calls the Cloud Billing API to unlink it. In simulation mode it logs the proposed change.

## Prerequisites

- An authenticated `gcloud` CLI with permissions to enable APIs, deploy the function, configure Pub/Sub and Monitoring, and create budgets and IAM bindings. Project-level access alone does not grant permissions on a billing account.
- A host project with billing enabled and protected projects that share the billing account specified in the script.
- Control of publisher access to the alert topic. The function trusts the project ID in the message and uses the permissions of its service account.

The script creates a dedicated service account and grants it
`roles/billing.admin` on the billing account and
`roles/billing.projectManager` on each protected project. The account-level
grant can affect any project linked to that billing account. `PROJECTS`
controls which alerts the script provisions, and the handler accepts the
project ID from each message. Review the scope of the grants and restrict
publisher access before enabling the billing action.

## Setup and simulation

Clone this repository. The examples below use disposable Google Cloud projects that you control. Obtain authorization for cloud resource creation and any resulting charges before running them.

```bash
git clone https://github.com/QuantumCode-AI/gcp-billing-killswitch.git
cd gcp-billing-killswitch
```

Before running [`deploy.sh`](deploy.sh), replace its `HOST_PROJECT`,
`BILLING_ACCOUNT`, `BUDGET_AMOUNT` and `PROJECTS` values with your own
sandbox configuration. Verify the active Google Cloud identity and use a
dedicated CLI configuration because the script changes its active project.
Use an alert topic dedicated to this sandbox.

**The setup command provisions resources, changes IAM and can incur charges
in simulation mode.** The flag sets `SIMULATE_DEACTIVATION=true` on the
function. When the handler would unlink billing, it logs the proposed action
and returns before calling the Billing API. If your review must avoid cloud
charges or IAM changes, review the code and deployment settings without
running the setup command or publishing test messages.

```bash
bash deploy.sh --simulate
```

After deploying to the sandbox, verify `SIMULATE_DEACTIVATION=true` on the
function before sending any message. Inspect the topic, Monitoring policies
and budgets. The script skips some existing
resources and some failures can leave a partial configuration. Re-running it
can create duplicate budgets.

This example sends a synthetic budget notification to the sandbox topic.
Replace the uppercase placeholders with the IDs of the sandbox host and a
disposable protected project you own. The two amounts are message fields for
the simulated notification.

```bash
gcloud pubsub topics publish billing-alerts \
  --project=YOUR_SANDBOX_HOST_PROJECT \
  --message='{"costAmount":150,"budgetAmount":100,"budgetDisplayName":"test","currencyCode":"USD"}' \
  --attribute='billing.googleapis.com/ProjectId=YOUR_SANDBOX_PROTECTED_PROJECT'

gcloud functions logs read kill-billing \
  --project=YOUR_SANDBOX_HOST_PROJECT --region=us-central1 --limit=20
```

Look for `[SIMULATE] Would have disabled billing for ...` with the expected
project ID. This verifies the injected message. Independently check that a
notification emitted by each configured source reaches the function and
resolves the intended project in simulation.

## Switching an existing function between modes

Running `bash deploy.sh` without arguments provisions the full setup with
`SIMULATE_DEACTIVATION=false`. For an existing function, update its runtime
environment variable with `gcloud functions deploy --update-env-vars`. This
avoids re-running the script's IAM, topic, policy and budget setup. Updating
the function can create a new build or revision and may incur charges.

After authorization, the operator can enable live billing actions by
deploying the already approved source for the existing function. Replace the
placeholders with the authorized host project and the path to the exact
approved source. Supply the source explicitly because omitting `--source`
can upload the current directory when the function was initially deployed
from a local path.

```bash
gcloud functions deploy kill-billing \
  --project=YOUR_AUTHORIZED_HOST_PROJECT --region=us-central1 \
  --source=/path/to/approved/function-source \
  --update-env-vars=SIMULATE_DEACTIVATION=false
```

Before enabling, confirm both alert sources resolve the expected projects in
simulation and review publisher access, service-account permissions and the
recovery plan. Confirm that the deployment succeeded and check the active
function configuration.

To restore simulation, use the same function, host and approved source with
`--update-env-vars=SIMULATE_DEACTIVATION=true`. After an incident, verify the
active configuration shows `true` and address the incident before re-linking
billing through **Billing → My projects**. Then check each affected service.

## Tuning the spike threshold

`SPIKE_WINDOW_SECONDS` sets the Monitoring alignment period and defaults to
300 seconds. The policy uses `ALIGN_RATE`, so `SPIKE_THRESHOLD` applies to the
per-series rate in requests per second. Tune it against observed rates.
Existing policies are skipped by the script and need a policy update to take
a changed threshold.

`BUDGET_AMOUNT` sets the amount for each project's monthly budget
notification. Google Cloud budgets notify when a threshold is reached. The
time depends on when billing data and the alert arrive.

## Files

| File | Description |
|---|---|
| [`main.py`](main.py) | Function entry point and both alert handlers |
| [`requirements.txt`](requirements.txt) | Python dependencies |
| [`deploy.sh`](deploy.sh) | Setup for APIs, IAM, Pub/Sub, the Python 3.11 runtime and alert policies |

## License

MIT.
