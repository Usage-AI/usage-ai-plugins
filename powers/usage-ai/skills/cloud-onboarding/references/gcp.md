# Connect Google Cloud

Connecting Google Cloud grants Usage AI's service account a custom IAM role named `UsageAI` and read access to your BigQuery billing exports. Usage AI reads billing, commitments and resource inventory; it cannot deploy, stop, resize, delete or change your resources. With the **Limited write** access level, Usage AI support can also buy the commitments it recommends for you.

## Prerequisites

- A Usage AI login with a confirmed email and a named organization (see the start guide).
- **Organization scope:** the Organization Administrator role (or another role that can create organization custom roles and set organization IAM policy) on your Google Cloud organization, and your numeric **organization ID**.
- **Project scope** (when a reseller or partner manages your billing account, or you cannot grant at the organization): permission to create custom roles and set IAM policy on each project, and the list of **project IDs**.
- **Billing account access:** Billing Account Administrator on each billing account (to turn on exports and grant billing access). If a reseller manages the billing account, they run the billing-account lines of the script for you.
- **BigQuery billing exports** for each billing account (below). Turn them on as early as possible: Google only starts writing them after you enable them.
- Google Cloud Shell, or the `gcloud` and `bq` command-line tools signed in as an account with the roles above.

## Billing exports

Usage AI sizes Google Cloud commitments from your own BigQuery billing exports. For each billing account:

| Export | Needed | Why |
|---|---|---|
| **Detailed usage cost** (resource-level; table `gcp_billing_export_resource_v1_<billing account>`) | Required | Daily cost per resource and which commitment covered it. Per-resource recommendations and measured savings need this one. |
| Pricing (table `cloud_pricing_export`) | Recommended | Your list and contract prices, so savings use your own rates. |
| Committed use discount metadata (table `cud_subscriptions_export`) | Recommended | The commitments you already hold, so they are never recommended twice. Google writes it into **its own new dataset**; do not reuse the Detailed export's dataset. |

- **Standard usage cost** (`gcp_billing_export_v1_…`) is not enough: it has no resource detail, so it cannot produce per-resource recommendations. Enable the Detailed export and give Usage AI that table.
- **Choose the US or EU multi-region** for the export dataset. A multi-region dataset receives history from the start of the previous month; a single-region dataset starts empty, so recommendations wait for history to build up.
- Do not set a table or partition **expiration** on the export dataset; expired history cannot be analysed.
- Google can take **up to 5 days** to deliver a newly enabled export's first data (Pricing up to 48 hours).

## Access levels and permissions

| Access level | What it allows |
|---|---|
| Limited write (default) | Analyse costs and recommend commitments, and lets Usage AI support buy recommended commitments for you. Adds commitment creation and update, billing subscription create and update, and Google Cloud Marketplace order permissions. |
| Read only | Analyse costs and recommend commitments. No purchase permissions. |

Least privilege: choose **Read only** unless you want Usage AI support to buy commitments for you. In **Manage Permissions**, untick services you do not use. Services: Compute Engine, GKE, Cloud Run, Cloud SQL, AlloyDB, Dataflow, Spanner, Bigtable, Managed Kafka, Firestore, Memorystore (all on by default) and BigQuery slots (off by default; turn it on if you use BigQuery reservations).

What gets granted:

- **The `UsageAI` custom role** at the organization (or on each listed project), containing list/get permissions for the selected services, billing and commitment read permissions, project and folder listing (organization scope only), monitoring time series reads and commitment recommendation reads, plus the purchase permissions at Limited write.
- It is bound to **two members**: Usage AI's service account and a Usage AI support identity (the setup script names it).
- **Billing accounts:** a billing account inside your organization gets the same `UsageAI` role; one outside it gets `roles/billing.viewer` (plus `roles/consumerprocurement.orderAdmin` at Limited write).
- **BigQuery:** `roles/bigquery.dataViewer` on the export datasets only. No BigQuery Job User role is needed in your projects; Usage AI runs its queries in its own project.

## Steps in the dashboard

Open **Connect Cloud → Connect GCP** (or **Settings → Integrations → Connect Google Cloud Accounts**).

### Step 1 — Prerequisite and access level

1. Tick **I have Organization Administrator Role** (required on this page even for project scope; tick it if you hold the permissions above).
2. **Access level:** Limited write or Read only. Use **Manage Permissions** to choose services.

### Step 2 — Assign the custom role ("Assign GCP Custom Role")

1. **Choose where to grant access:**
   - **Organization**: enter your organization ID (numbers only, from **IAM & Admin → Settings**; **Open GCP Organization** opens it).
   - **Projects (reseller-managed billing account)**: enter the project IDs, comma separated.
2. Click **Open GCP Cloud Shell** and run the **Google Cloud role setup script** shown. It creates the `UsageAI` role and binds it to the service account and the support identity.
3. Click **Verify Access**. It checks that Usage AI can now list your projects; new grants can take a minute or two to apply. Success shows "Access verified · N project(s) found".

### Step 3 — Connect billing exports ("Connect Billing Exports")

Choose **Connect now** (recommended) or **Set up later**. With **Set up later** you can finish the connection, but commitment recommendations start only after a billing account administrator adds the exports from **Settings → Integrations**.

1. **Turn on the billing exports.** If you do not have an export dataset yet, run the **Create the export dataset** commands in Cloud Shell (they enable the BigQuery APIs and create the dataset in the location you pick). Then click **Open billing export** and enable **Detailed usage cost**, **Pricing** and **Committed use discount** exports into that project. **View setup steps** walks through it.
2. **Tell us where the exports are.** One row per billing account: billing account ID (`XXXXXX-XXXXXX-XXXXXX`), export project ID, dataset name, dataset location, and the CUD metadata dataset if you enabled that export. Table names default to Google's names; change them only if yours differ.
3. **Give Usage AI read access.** Run the **Billing export access script** in Cloud Shell. It grants read access on the export datasets and billing access on each billing account. If a reseller manages a billing account, send them that account's lines.

If the export project is inside a **VPC Service Controls perimeter**, open **Export project inside a VPC Service Controls perimeter?** and add the ingress and egress rules shown to your perimeter's existing policy (they replace the current rules, so append rather than overwrite).

### Step 4 — Select projects ("Select Project(s)")

Every discovered project is pre-selected. Untick projects you do not want connected, then click **Complete Integration**.

### Step 5 — Finish

The finish page says "Google Cloud integration is complete!". A notice tracks the first analysis:

- "We are loading your Google Cloud billing history and preparing your first recommendations…" — the first run is working.
- "Your first Google Cloud results are ready."
- "Google has not delivered your first billing export yet; this can take up to 5 days after it is turned on…" — nothing to do; results follow the next daily refresh after the data arrives.
- "Commitment recommendations start once the billing exports are added from Integrations." — no export was given.
- "We could not finish preparing your first Google Cloud results…" — click **Retry**, or wait for the next daily refresh.

## What you run on your side

| Where | What |
|---|---|
| Cloud Shell (organization or project admin) | The role setup script: `gcloud iam roles create UsageAI …` and `gcloud organizations add-iam-policy-binding …` (or the per-project equivalents) |
| Billing console → Billing export | Enable Detailed usage cost, Pricing and Committed use discount exports to BigQuery |
| Cloud Shell (export project owner) | Optional dataset creation: `gcloud services enable bigquery.googleapis.com bigquerydatatransfer.googleapis.com` and `bq mk --dataset` |
| Cloud Shell (export project and billing admins) | The billing export access script: BigQuery `GRANT roles/bigquery.dataViewer ON SCHEMA …` per dataset, and billing account role bindings |
| VPC Service Controls (only if used) | Append the shown ingress and egress rules to the perimeter |

## How to verify

1. **Verify Access** in Step 2 shows "Access verified · N project(s) found".
2. After finishing, open **Settings → Integrations → View Google Cloud Projects → Verify access**. The **Google Cloud access** check lists each item as Confirmed, Needs attention or Not checked yet:

| Check | Confirmed means | If it needs attention |
|---|---|---|
| Service account | Usage AI can sign in as its service account | Usage AI-side; contact support |
| Billing Account Viewer | Usage AI can read each billing account | Re-run the billing-account lines of the export access script (or ask your reseller) |
| Detailed usage cost export | The Detailed table is readable and fresh | See "Known problems" for the reason shown |
| Pricing export | The Pricing table is readable and fresh | Enable the Pricing export, or correct its table name |
| CUD metadata export | The CUD metadata table is readable and fresh | Enable it into its own dataset, and enter that dataset |
| Project discovery | The `UsageAI` role can list your projects | Re-run the role setup script; check the organization ID |
| Compute inventory | The `UsageAI` role can list Compute Engine resources | Re-run the role setup script with Compute Engine selected |
| Commitment purchasing (Limited write only) | Purchase permissions are in place | Re-run the scripts at Limited write |

3. If **Google Cloud access needs attention** appears later, click **Review**, then fix with **Update permission** (role) or **Fix billing export** (export).

## Access granted before a service was supported

If you connected before Usage AI supported a service (for example Managed Kafka, Cloud Run worker pools or Cloud Functions), your `UsageAI` role lacks that service's permissions and those listings are refused. The access check may show "Missing permission: …" for it. Open **Settings → Integrations → Google Cloud → Update permission**, choose the access level and services, run the shown `gcloud iam roles update UsageAI --add-permissions=…` script, tick **I have run the scripts** and **Save and check access**. Missing permissions are added; one is removed only when you lower the level or untick a service.

## Known problems

| What you see | Why | What to do |
|---|---|---|
| "An organization ID is numbers only, like 123456789012." | The organization ID is mistyped or is a name | Copy the numeric ID from IAM & Admin → Settings |
| "Enter the project IDs you granted access on." | Project scope with no project IDs | List the project IDs the role script ran on |
| "Error while fetching GCP projects." / "Failed to get GCP projects" | The role is not applied yet, the organization ID is wrong, or (project scope) a listed project was not granted or has no billing account | Wait two minutes after running the script and verify again. Check the organization ID. For project scope, run the script on every listed project |
| "Timed out! Operation is taking longer than expected!" | Listing a very large organization took more than 10 minutes | Retry; if it repeats, contact support |
| "No GCP projects found yet — go back and verify your custom role assignment." | No project is visible to the role | Re-run the role setup script and **Verify Access** |
| "Project … is already connected to another organization" | Another Usage AI organization already connected that project | Contact support; a project can belong to one Usage AI organization |
| "The CUD metadata export needs its own new dataset." | The CUD metadata dataset is the same as the Detailed export's | Enter the dataset Google created for the CUD export |
| "This billing account is already listed." | Duplicate billing account row | Remove the duplicate row |
| "This is not a valid …" | A billing account, project, dataset, table or region does not match Google's format | Billing accounts look like `012345-6789AB-CDEF01`; regions like `europe-west1` (lower case) |
| "Failed to add GCP projects — please try again." / "Failed to add GCP credentials — please try again." | Saving failed | Retry once; if it repeats, contact support before retrying again |
| `gcloud … add-iam-policy-binding` fails with a message about the member not being in a permitted customer or domain | Your organization restricts IAM members to listed domains (domain-restricted sharing) | Ask support for Usage AI's directory customer ID and organization principal set, add them to `constraints/iam.allowedPolicyMemberDomains` (or the managed `iam.managed.allowedPolicyMembers` constraint), then run the script again |
| Access check: **Detailed usage cost export — Needs attention** | The check does not show the exact reason on screen. Common causes, in order: the table given is the Standard export (`gcp_billing_export_v1_…`) rather than the Detailed one; the project, dataset or table name is wrong; the export is turned off or has not delivered data yet; Google's export service lost access to the dataset; the dataset sits inside a VPC Service Controls perimeter | In BigQuery, open the export dataset and confirm: the table name starts with `gcp_billing_export_resource_v1_`; it has rows from the last two days; the dataset and table have no expiration set. Correct the names with **Fix billing export**, re-enable the export in the Billing console if it stopped, and add the VPC Service Controls rules if a perimeter applies. A newly enabled export can take up to 5 days. If all of this looks right, contact support: support can see the exact reason |
| **Pricing export** or **CUD metadata export — Needs attention** although you did not enable them | These exports are recommended and are checked even when not entered | Enable them (CUD metadata into its own dataset) and enter them with the export details, or accept less precise savings |
| First results "could not finish", although the access check is green | The dataset location entered does not match the dataset's real location | Correct the location (US, EU, or the exact region) with **Fix billing export**, then **Retry** |
| "Utilization and billing are manual for this account." | No billing export is recorded | Add the Detailed export: **Connect a billing export** |
| "Missing permission: …" for one service | The role predates that service, or you did not select it | **Update permission** (above), or ignore if you do not use the service |
| "Usage.ai cannot sign in as its service account" | A problem on Usage AI's side, or (rarely) an organization policy blocking the service account | Contact support |
| "… is missing or not updating" (for a billing export) | Same causes as "Detailed usage cost export — Needs attention" | Same checks as that row |
| "Project … cannot be read (…)" | The project was deleted, moved out of the organization, or the role was removed from it | Re-run the role setup script for that project, or untick it if it is gone. A project that stays unreadable is eventually removed from the connection |
| "Not enabled: …" | A Google Cloud API that the listing needs is turned off in that project | Usually expected when you do not use that service there; enable the API if you do |
| "The access check could not run. Try again in a minute." | Usage AI could not run the check | Retry in a minute; if it repeats, contact support |
| Access shows "Unknown" for a long time | The check has not completed recently | Click **Verify access**. If it still shows Unknown after a day, contact support |

## After you connect

See "After you connect" for when inventory, commitments, utilization and recommendations appear.
