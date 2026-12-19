# Start here: connecting your clouds to Usage AI

Usage AI reads your cloud billing and usage data, then recommends commitments (Savings Plans, Reserved Instances, Committed Use Discounts) and shows the savings they produce. Connecting a cloud gives Usage AI read access. Usage AI never needs your passwords, access keys or service-account keys in a conversation.

## Rules for this conversation

- This assistant guides. It cannot connect a cloud, create roles or change settings for you. Every action happens in the Usage AI dashboard or in your own cloud console, done by you.
- Never paste passwords, access keys, client secrets, service-account key files or tokens into the conversation. If you have, rotate that secret.
- Role ARNs, external IDs, project IDs, billing account IDs and dataset names are not secrets, but share only what a step asks for.
- Readiness is shown in the dashboard. A completed step in this conversation does not prove the connection works; the dashboard's verification does.

## Before you start

1. Sign in to the Usage AI dashboard. If you do not have an account yet, sign up first (see "Signing up" below).
2. Confirm your email address. Until it is confirmed, an evaluation account can fill in profile details but cannot name its organization or connect a cloud.
3. Name your organization on the "Let's set up your organization" step. The name cannot be changed later from the dashboard; contact support if it needs to change.
4. Open **Connect Cloud** in the dashboard and pick a provider.

### Signing up

- **Directly:** sign up with your work email or Google. Email sign-ups confirm their address from the link we email. If your company already uses Usage AI, see "Joining your company's existing account" below.
- **Through AWS Marketplace:** subscribe to Usage AI in AWS Marketplace (public listing or a private offer). AWS sends you to the Usage AI sign-up page with a one-time session link. Complete sign-up in that same browser tab and do not sign in with a different account first; the link is what ties your Marketplace subscription to your Usage AI organization. If you were already signed in, sign out and open the Marketplace link again.

### Joining your company's existing account

When you confirm your email, Usage AI looks for exactly one existing, set-up organization whose members share your email domain. If it finds exactly one, you join it with read-only access and your new empty organization is removed. If it finds none, or more than one, nothing happens and you stay in a new empty organization. Personal email domains never auto-join. If you expected to join your company's account and did not, do not name or set up the new organization; ask an admin of your company's account or Usage AI support to add you.

## Which cloud first

Use this order unless the customer has a reason to differ:

1. **The cloud with the largest on-demand compute or database spend.** Commitment savings scale with steady on-demand spend.
2. **AWS before others when spend is similar.** AWS has the most complete recommendation coverage and the shortest path to first recommendations.
3. **Google Cloud** next. Its recommendations need the Detailed billing export, which only starts collecting data once enabled, so enable it early even if you connect other clouds first.
4. **Azure** when it has meaningful commitment-eligible spend.

You can connect several clouds; each is independent.

## Decision tree

```
Do you already have a Usage AI account?
├─ No → Did you arrive from AWS Marketplace?
│        ├─ Yes → Sign up from the Marketplace link, same tab (Marketplace path).
│        └─ No  → Sign up directly. Does a colleague already use Usage AI?
│                 ├─ Yes → Confirm your email; you may auto-join. If not, ask their admin to invite you.
│                 └─ No  → Continue.
└─ Yes → Sign in.

Which cloud? (see "Which cloud first")
├─ AWS
│   ├─ Do you use AWS Organizations?
│   │   ├─ Yes → Connect from the management (payer) account. Choose CloudFormation with
│   │   │        StackSets so member accounts get the role too.
│   │   └─ No  → Connect each account (CloudFormation, Terraform or manual IAM).
│   ├─ Do you want Usage AI to buy commitments for you?
│   │   ├─ Yes → Pick the access level that includes purchase permissions.
│   │   └─ No  → Pick read-only.
│   └─ Can you change Cost Explorer settings? Enable hourly granularity first.
├─ Google Cloud
│   ├─ Can you grant roles at the organization level?
│   │   ├─ Yes → Organization scope.
│   │   └─ No (reseller, partner or limited admin) → Project scope, list each project.
│   ├─ Is a Detailed (resource-level) billing export to BigQuery enabled for each billing account?
│   │   ├─ Yes → Have the project and dataset ready.
│   │   └─ No  → Enable it now; history starts from the day you enable it.
│   ├─ Want Usage AI support to buy commitments for you?
│   │   ├─ Yes → Limited write (the default).
│   │   └─ No  → Read only.
│   └─ Does your organization restrict sharing to listed domains? → Allow Usage AI's identity first.
└─ Azure → follow the Azure guide when it is listed; otherwise the dashboard's Azure pages.
```

## Questions to ask the customer

Ask only what the next step needs. Never ask for secrets.

**About the account**
- Do you already have a Usage AI login? Did you come from AWS Marketplace or a private offer?
- Is anyone else at your company already using Usage AI?
- Is your email confirmed?

**About AWS**
- Do you use AWS Organizations, and do you have admin access to the management (payer) account?
- Roughly how many member accounts? Are any in a different AWS Organization or recently moved between payers?
- Can you run CloudFormation (with StackSets), Terraform, or only create IAM roles by hand?
- Do you want Usage AI to purchase commitments on your behalf, or read-only?
- Is Cost Explorer enabled, and can you turn on hourly granularity?
- Do you run Fargate workloads you want included?
- Are any regions opted in that are blocked by a service control policy?

**About Google Cloud**
- Do you have an organization, and can you grant IAM roles at the organization level? If not, which projects should Usage AI see?
- Which billing accounts pay for those projects?
- For each billing account: is a Detailed billing export to BigQuery enabled? Which project and dataset? Are the Pricing export and committed use discount export enabled?
- Does an organization policy restrict IAM members to specific domains?
- Do you want Usage AI support to buy commitments on your behalf (Limited write) or read only?
- Is the export project inside a VPC Service Controls perimeter?

**About expectations**
- Is this an evaluation or a paid engagement?
- Which services matter most (compute, databases, analytics)?
