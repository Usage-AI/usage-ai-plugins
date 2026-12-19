# Connect AWS

Connecting AWS creates an IAM role in your account that Usage AI assumes to read billing, usage and commitment data. Usage AI cannot deploy, stop, resize, delete or change your workloads. With the Commitment Management access level the role can also buy and modify commitments (Reserved Instances, Savings Plans) on your behalf.

## Prerequisites

- A Usage AI login with a confirmed email and a named organization (see the start guide).
- IAM permissions in the AWS account you connect: create IAM policies and roles (and, for CloudFormation, create stacks).
- **If you use AWS Organizations:** admin access to the management (payer) account, and for the StackSet path, **trusted access for CloudFormation StackSets enabled** in AWS Organizations.
- Permission to change **Cost Explorer settings** in the management (payer) account, or in a standalone account.
- Choose one setup method you can run: CloudFormation (recommended), Terraform, or creating the IAM role by hand.

## Access levels and permissions

You choose one access level and the services it covers. Least privilege: pick **Billing & Usage Analysis (Read Only)** unless you want Usage AI to buy commitments for you, and untick services you do not use.

| Access level | What it allows |
|---|---|
| Billing & Usage Analysis (Read Only) | Read billing, usage, reservation and Savings Plan data. No commitment purchases and no changes to workloads. |
| Commitment Management (Limited Write) | Everything above, plus commitment actions only: buying, modifying, exchanging and listing Reserved Instances and buying Savings Plans for the services you select. No workload or infrastructure changes. |

Every role, Read Only included, has read access to billing and cost data (Cost Explorer, Cost and Usage Reports, pricing, Savings Plans, Organizations account listing, CloudWatch metrics, Auto Scaling and service quota reads). Every role can also open and manage AWS Support cases (`support:*`) and request service quota increases. Each selected service adds its own read actions (for example `ec2:Describe*` or `rds:Describe*`), and with Limited Write its purchase actions. Open **Manage Permissions** on the access-level step to see and copy the exact policy for your selection; that JSON is what the role gets.

Services you can select: EC2, RDS, ElastiCache, OpenSearch, Redshift, Timestream, Fargate, DynamoDB.

The role trusts only Usage AI's AWS identity and only with your **external ID**, a value the dashboard generates for this connection. Keep the external ID as shown; do not edit it.

## Steps in the dashboard

Open **Connect Cloud → Connect AWS** (or **Settings → Integrations → Connect AWS Accounts** if you already have a cloud connected).

### Step 1 — Name the connection and choose access

1. **Account nickname:** a name you will recognise, for example "Production AWS".
2. **Access level:** Read Only or Limited Write (see above). Use **Manage Permissions** to untick services you do not want covered.
3. **Setup method:** CloudFormation (recommended), Manual IAM Role, or Terraform. Pick CloudFormation if you have AWS Organizations and want member accounts covered.

Only one CloudFormation connection can be in progress at a time; finish it before starting another.

### Step 2 — Enable hourly cost data

Every method starts here ("Enable hourly AWS cost data"):

1. Click **Open Cost Explorer Settings** (opens AWS Cost Explorer settings in the management or standalone account).
2. Turn on **Cost and usage data for all AWS services at hourly granularity**.
3. Click **Save Preferences** in AWS.
4. Tick **I enabled hourly costs and saved the changes.**

On the same step, the **Fargate recommendations** switch controls whether Fargate costs are analysed. Leave it on unless you do not want Fargate covered.

If Cost Explorer was never enabled on the account, AWS needs about 24 hours to prepare current-month data after you enable it, and a few more days for earlier months.

### Step 3 — Create the role (pick the method you chose)

#### CloudFormation (recommended for AWS Organizations)

**Create Stack**
1. Click **Open AWS Quick Create**. It opens CloudFormation in `us-east-1` with the stack name `Usage-Stack` and your external ID filled in. Create the stack in the management account (or the standalone account).
2. When the stack finishes, open its **Outputs** tab, copy the **role ARN** and paste it into the dashboard. The field checks the format `arn:aws:iam::<12-digit account>:role/<name>`.
3. To cover member accounts, enable **trusted access** for StackSets in AWS Organizations (link on the page), then tick **I have enabled trust access to enable stack sets**.
4. Click **Continue**. The dashboard checks the role and lists the accounts in your organization.

The Quick Create link is valid for about an hour. If CloudFormation reports the template URL as unavailable, go back one step and return to **Create Stack** to get a fresh link.

**Review linked AWS accounts**
The dashboard lists every member account it found. All of them are included. Use **Export CSV** to check the list. If it shows no member accounts and you expected some, check that you used the management account; if you are connecting a standalone account, click **Finish Integration**.

**Verify the StackSet deployment**
1. Click **Open AWS Cloudshell** (in the management account, `us-east-1`).
2. Copy and run the two commands shown. The first creates the StackSet `Usage-Stack` (service-managed, auto-deployment on). The second deploys it to your organization's root organizational unit, so every current and future member account gets the role `UsageAICloudformation`.
3. The `create-stack-instances` command prints an `OperationId`. Paste it into **Stack set Operation ID** and click **Continue**.
4. The finish page shows "CloudFormation is still running" and updates by itself when AWS reports the operation finished. Keep the page open.

#### Terraform

1. Make sure Terraform is authenticated to the AWS account you are connecting.
2. Copy the `main.tf` shown into your Terraform project. It creates an IAM policy and a role named `UsageAI` that trusts Usage AI with your external ID, and outputs the role ARN.
3. Run `terraform init` and `terraform apply`.
4. Copy the role ARN from the output and paste it under **Paste the generated Role ARN**. The output is named `usage_role_arn` (the page refers to it as `usageai_role_arn`; it is the same value).
5. Click **Complete Integration**.

#### Manual IAM role

**Create the policy**
1. Click **Open IAM Policies**, choose the JSON editor and replace its contents with the **Usage Dynamic Policy** shown.
2. Name the policy `UsageAI` and create it. Tick **I created the UsageAI policy in AWS.**

**Create the role**
1. Click **Open AWS IAM Roles → Create role**. Under **Select trusted entity**, choose **Custom trust policy** and paste the trust policy shown (it names Usage AI's AWS principal and your external ID).
2. Attach the `UsageAI` policy.
3. Name the role `UsageAI`, then click **Create role**. (AWS asks for the name before the final Create role button.)
4. Tick **I created the UsageAI role in AWS.**

**Connect**
1. Open the role and copy its ARN.
2. Paste it under **Paste the Role ARN** and click **Complete Integration**.

### Step 4 — Finish and start the first analysis

The finish page says "AWS integration is complete!". Then:

1. Click **Visit AWS Dashboard**. This starts the first data refresh and the first recommendations for the new account; a "Generating Recommendations" dialog appears.
2. Do not use **Add another Cloud** first if you want recommendations straight away: it skips the immediate refresh, and the account is then picked up by the regular schedule instead.

If some member accounts are listed as failing verification, see "Known problems".

## What you run on your side

| Method | Where | What |
|---|---|---|
| All | AWS Billing console, Cost Explorer settings | Turn on hourly granularity, save |
| CloudFormation | CloudFormation console, management account, `us-east-1` | Create stack `Usage-Stack` from the Quick Create link |
| CloudFormation | AWS Organizations settings | Enable trusted access for StackSets |
| CloudFormation | AWS CloudShell, management account | `aws cloudformation create-stack-set …` and `aws cloudformation create-stack-instances …` as shown |
| Terraform | Your workstation or pipeline | `terraform init`, `terraform apply` with the shown `main.tf` |
| Manual | IAM console | Create policy `UsageAI`, create role `UsageAI` with the custom trust policy |

## How to verify

1. The finish page shows "AWS integration is complete!" and lists any accounts that failed verification.
2. **Settings → Integrations → View AWS Accounts** lists each connected account with its access mode.
3. Recommendations appear under **Recommendations** after the first analysis (see "After you connect").

A status of "Unknown" on a newly connected account means it has not been checked yet; it is not an error by itself.

## Management and member accounts

- Connect from the **management (payer) account** when you use AWS Organizations. Cost Explorer and commitment data are consolidated there, and the StackSet covers member accounts.
- A **member account connected on its own** works, but shows "Uncategorized" as its organization until Usage AI can resolve its payer. That is expected.
- **New member accounts** that join your organization later get the role automatically from the StackSet. Paid accounts pick them up in the next nightly run. Accounts not yet on a paid plan do not pick them up automatically; ask support.
- **Large organizations** (hundreds of member accounts) are supported; the account list is paged.
- **Moving an account to a different payer or AWS Organization:** tell support before or right after the move. AWS Cost Explorer in the new payer does not include the account's history from before it joined, and Usage AI needs to re-link the account to its new payer. Until that is done, commitment utilization for the moved account can be missing for some days.

## Known problems

Match the exact message the customer sees.

| What you see | Why | What to do |
|---|---|---|
| "Please use your company email!" at sign-up | Personal email domains are not accepted | Sign up with your work email |
| "Registration already exists" | The email already has an account (including a sign-up that failed half way) | Sign in instead, or reset the password. If you came from AWS Marketplace and sign-up failed the first time, contact support so the subscription is linked |
| "Invalid Session Id!" | The AWS Marketplace link is damaged or incomplete | Open Usage AI from AWS Marketplace again (Marketplace → your subscriptions → Set up product). If it repeats, contact support |
| Marketplace sign-up landed you in a normal account, or you were signed out when opening the Marketplace link | You were signed in already; the Marketplace link has to be used on a fresh sign-in or sign-up | Sign out, open the Marketplace link again, and sign up or sign in in that same tab |
| "Email verification required" on most pages | Email not confirmed yet | Use **Resend link** on the Check your inbox page and open the newest link |
| "This link is invalid or has expired" / "Invalid Request! Please request a new link." | Old or superseded verification link (requesting a password reset replaces it) | Request a new link |
| You landed in an empty organization although your company uses Usage AI | Auto-join only happens when exactly one company account matches your email domain | Do not name the new organization; ask your company's admin or support to add you |
| "Please enter an account name" | Nickname empty | Fill in **Account nickname** |
| "Role ARN cannot be empty" / "Invalid ARN format" | ARN missing or mistyped | Copy the role ARN from the IAM role page or the stack Outputs; it must look like `arn:aws:iam::123456789012:role/UsageAI` |
| "Insufficient permissions for …" | Usage AI could not assume the role, or the role lacks the selected services' permissions. Most often the trust policy principal or external ID does not match | Check the role's trust policy first: principal and external ID exactly as shown in the dashboard. Then check the attached policy matches the shown JSON. Save, wait a minute and retry |
| "Invalid parameters: …" | The ARN or external ID is malformed | Re-copy the ARN; do not edit the external ID |
| "Invalid Role ARN" | The check could not complete (AWS throttling or a Usage AI-side problem), not necessarily a wrong ARN | Wait a minute and retry. If it repeats, contact support |
| "Duplicated account is not allowed" / "Duplicated root account is not allowed" | This account is already connected with overlapping services | Use **Update policy** on the existing account instead of adding it again |
| "Failed to complete the AWS integration — please try again." / "Unable to add AWS account" | Saving the account failed | Retry once. If it repeats, contact support with the time and the account ID |
| "Unable to fetch stackset template url" / "Failed to fetch stackset template url" | The template could not be generated | Retry; if it repeats, use Terraform or Manual IAM, or contact support |
| CloudFormation says the template URL is not available | The Quick Create link expired (about an hour) | Go back to **Create Stack** for a fresh link |
| "Unable to fetch child accounts" / "Failed to verify account" | The role in the management account cannot list your organization's accounts | Confirm you created the stack in the management account and pasted that stack's role ARN |
| "Please confirm you have enabled trust access." | The trusted-access box is not ticked | Enable trusted access for StackSets in AWS Organizations, then tick the box |
| "Operation Id can not be empty." | No operation ID entered | Paste the `OperationId` printed by `create-stack-instances` |
| "CloudFormation stack operation failed." / "CloudFormation status check failed. Verify the operation ID and try again." | The StackSet operation failed, or the ID is wrong | In CloudFormation → StackSets → `Usage-Stack` → Operations, check the operation and the per-account status reasons. Fix (often a service control policy or a missing trusted access), re-run `create-stack-instances`, and use the new operation ID |
| "Checking CloudFormation status failed due to permission issue." | The management-account role cannot read the StackSet operation | Check the stack in the management account finished and its role ARN was the one pasted |
| Finish page says complete, but member accounts are missing | The StackSet operation was stopped, or some accounts failed | Check the operation in CloudFormation → StackSets. Re-run `create-stack-instances` for the missing accounts |
| "{n} account(s) failed verification. Contact support if you need help." | The role did not reach those accounts yet, or a service control policy blocks it | Check those accounts' stack instances; once the role exists there, contact support to add them |
| "A CloudFormation integration is already in progress." | A previous CloudFormation connection was not finished | Finish it from the finish page, or contact support if it is stuck |
| Terraform output name not found | The page mentions `usageai_role_arn`; the configuration outputs `usage_role_arn` | Copy the `usage_role_arn` value |
| "Unable to start the post-onboarding refresh. You can retry from Integrations." / "Recommendation generation failed to start." | The first analysis did not start | Wait for the scheduled analysis (overnight on a paid plan; for evaluation accounts within a day at first, later weekly), or contact support to start it |
| No recommendations after connecting | You clicked **Add another Cloud** instead of **Visit AWS Dashboard**; the account has no steady on-demand usage yet; or the scheduled analysis has not run yet | See "After you connect" for timing. If nothing appears after two days (or after the next Monday for accounts not on a paid plan), contact support |
| Recommendations appeared and then disappeared the next day | The first analysis ran before your existing Reserved Instances and Savings Plans were loaded; the next run accounts for them | Expected. The later run is correct |
| Data stops updating for an account | The role was deleted, its trust policy changed, or a service control policy now denies it | Restore the role with the same name, trust policy and external ID, or remove and reconnect the account |
| Some regions have no data | An opt-in region is disabled or a service control policy denies it | Expected when blocked. Allow the role in that region if you want it analysed |

## After you connect

See "After you connect" for when data, recommendations and billing appear.
