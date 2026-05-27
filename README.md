# 🔐 AWS & GitHub OIDC Federation — The Keyless Developer Lab

> **Built by:** CyberGracie | **Lab type:** Cloud Security / Zero-Trust Architecture  
> **Difficulty:** Beginner → Intermediate | **Completion time:** ~30 minutes

---

## 📖 Table of Contents

1. [The Problem — Why This Lab Exists](#-the-problem--why-this-lab-exists)
2. [The Solution — What OIDC Federation Is](#-the-solution--what-oidc-federation-is)
3. [How It Works — The Token Exchange Flow](#-how-it-works--the-token-exchange-flow)
4. [Prerequisites](#-prerequisites)
5. [Part 1 — Create the GitHub Repository](#-part-1--create-the-github-repository)
6. [Part 2 — Navigate to AWS IAM](#-part-2--navigate-to-aws-iam)
7. [Part 3 — Add the GitHub OIDC Identity Provider](#-part-3--add-the-github-oidc-identity-provider)
8. [Part 4 — Create the IAM Deployment Role](#-part-4--create-the-iam-deployment-role)
9. [Part 5 — Build the GitHub Actions Workflow](#-part-5--build-the-github-actions-workflow)
10. [Part 6 — Verify the Pipeline Succeeds](#-part-6--verify-the-pipeline-succeeds)
11. [Understanding the Results](#-understanding-the-results)
12. [Key Concepts Glossary](#-key-concepts-glossary)
13. [What's Next](#-whats-next)

---

## 🚨 The Problem — Why This Lab Exists

### The $10,000 Incident

Imagine this: an engineer at **Oligeks Tech** is working late, rushing to push a hotfix to GitHub. Without realising it, they commit a file containing their AWS Access Key ID and Secret Access Key to a **public repository**.

Within **2 minutes**, automated bot scripts that scan GitHub 24/7 for leaked credentials find the keys. By the time anyone notices, those bots have already:

- Spun up **dozens of EC2 instances** in multiple AWS regions
- Started running **crypto-mining software** at full capacity
- Racked up **$10,000 in AWS charges** — in a single night

This is not a hypothetical. This happens to real companies every week.

### The Root Cause

The real problem isn't that the engineer made a mistake — humans always make mistakes. The real problem is that the architecture *required* long-lived secrets to exist in the first place:

```
Traditional approach (dangerous):
GitHub Secrets → AWS_ACCESS_KEY_ID = "AKIA..."
GitHub Secrets → AWS_SECRET_ACCESS_KEY = "wJalrX..."
```

These credentials:
- **Never expire** unless manually rotated
- **Work from anywhere** — any IP, any machine, any person who finds them
- **Accumulate over time** — old keys get forgotten and never rotated
- **Are a single point of failure** — one leak = full account access

### The CTO's Order

After the incident, the CTO mandates a **Zero-Trust Keyless Architecture**:

> *"GitHub Actions must be able to deploy code to AWS without using any passwords, access keys, or secrets of any kind — stored anywhere."*

That is exactly what this lab builds.

---

## 💡 The Solution — What OIDC Federation Is

**OpenID Connect (OIDC)** is a modern identity protocol that allows two systems to establish trust using **cryptographically signed tokens** instead of shared secrets.

Instead of "here is a password you can use forever," OIDC says:

> *"Prove who you are right now using a signed certificate, and I'll give you a temporary key that expires in one hour."*

### The Old Way vs. The New Way

| | Traditional (Dangerous) | OIDC Federation (This Lab) |
|---|---|---|
| **Credentials stored in GitHub** | ✅ Yes — permanent keys | ❌ None whatsoever |
| **Credential lifetime** | ♾️ Forever (until rotated) | ⏱️ ~1 hour, then expired |
| **Works if stolen** | ✅ Yes — from anywhere | ❌ No — bound to GitHub's identity |
| **Rotation required** | ✅ Manual, painful | ❌ Automatic, every job |
| **Scope** | ❌ Often over-permissioned | ✅ Locked to your specific repo |
| **Audit trail** | ❌ Impossible to trace | ✅ Every assumption is logged |

---

## 🔄 How It Works — The Token Exchange Flow

Understanding the flow is essential before touching the console. Here is exactly what happens every time a GitHub Actions job runs:

```
┌─────────────────┐         ┌──────────────────┐         ┌─────────────────┐
│  GitHub Actions │         │   GitHub OIDC    │         │    AWS STS      │
│   (your job)    │         │  Token Issuer    │         │ Credential API  │
└────────┬────────┘         └────────┬─────────┘         └────────┬────────┘
         │                           │                             │
         │  ① "I need a JWT token"  │                             │
         │ ─────────────────────────>│                             │
         │                           │                             │
         │  ② Signed JWT issued      │                             │
         │ <─────────────────────────│                             │
         │                           │                             │
         │  ③ AssumeRoleWithWebIdentity(JWT)                       │
         │ ────────────────────────────────────────────────────────>
         │                           │                             │
         │                           │  ④ Verify JWT signature    │
         │                           │ <───────────────────────────
         │                           │ ───────────────────────────>
         │                           │                             │
         │  ⑤ Temporary credentials (expire in ~1hr)              │
         │ <────────────────────────────────────────────────────────
         │                           │                             │
         │  ⑥ Use temp creds to call AWS APIs (s3 ls, etc.)       │
         │ ────────────────────────────────────────────────────────>
```

**In plain English:**
1. Your GitHub Actions job starts and requests a **JWT (JSON Web Token)** from GitHub
2. GitHub signs that JWT with its private key and returns it to the job
3. The job sends the JWT to **AWS Security Token Service (STS)** asking to assume a role
4. AWS checks with the **OIDC provider** you configured: *"Is this token genuinely from GitHub?"*
5. AWS validates the signature and the conditions (audience, repo name) and issues **temporary credentials**
6. The job uses those credentials to do its work — they expire automatically after the session ends

**No password was ever stored. No secret was ever shared. Nothing to leak.**

---

## ✅ Prerequisites

Before starting, make sure you have:

- [ ] An **AWS account** with IAM admin access (or permissions to create IAM roles and identity providers)
- [ ] A **GitHub account** — free tier is fine
- [ ] Your **AWS Account ID** — a 12-digit number found in the top-right corner of the AWS Console (e.g. `367213325880`)
- [ ] A plain text document or notepad open — you'll collect values as you go

> **Tip:** Open AWS Console and GitHub in two separate browser tabs. You'll be switching between them frequently.

---

## 📁 Part 1 — Create the GitHub Repository

The first step is creating the GitHub repository that will contain your GitHub Actions workflow. This repository is the one AWS will trust — no other repository will be able to assume your IAM role.

### Step 1.1 — Create a new repository on GitHub

1. Log in to **github.com**
2. Click the **+** button in the top-right corner → **New repository**
3. Fill in the details:
   - **Repository name:** `aws-oidc-lab`
   - **Visibility:** Public *(for this lab — private works too)*
   - Leave README, .gitignore, and license as defaults (none)
4. Click **Create repository**

![Creating the GitHub repository with name aws-oidc-lab set to Public](images/1.png)

> **What you just did:** Created the repository that GitHub Actions will run workflows in. The name `aws-oidc-lab` and your GitHub username (`CyberGracie`) will be embedded in the AWS trust policy in Part 4 to scope access to this repo only.

---

## 🏛️ Part 2 — Navigate to AWS IAM

IAM (Identity and Access Management) is the AWS service that controls everything related to permissions and identity. All the work in this lab happens inside IAM.

### Step 2.1 — Open the AWS Console and go to IAM

1. Log in to **console.aws.amazon.com**
2. Look at the top-right corner — your **Account ID** is displayed next to your name. Write this down. You will need it in Part 4.
3. In the search bar at the top (or press `Alt+S`), type **IAM** and click the IAM result

![AWS Console home showing IAM in the Recently visited section with Account ID visible top-right](images/3.png)

### Step 2.2 — Familiarise yourself with the IAM Dashboard

Once inside IAM, take a moment to read the dashboard. You'll notice:

- **Security recommendations** — your root account has MFA enabled ✅ and no active access keys ✅ (this is the correct secure state)
- **IAM resources counter** — shows how many Roles, Policies, and Identity Providers currently exist
- **Left sidebar** — this is where all IAM navigation lives

![IAM Dashboard showing Security recommendations, IAM resources counter, and the Identity providers link in the left sidebar](images/2_1.png)

> **Key concept:** The IAM Dashboard's "Identity providers: 0" counter is about to become "1" after you complete Part 3. The counter is a quick health check of your account's trust relationships.

---

## 🔗 Part 3 — Add the GitHub OIDC Identity Provider

This is the step where you **teach AWS how to validate GitHub's digital signatures**. By adding GitHub as a trusted identity provider, you're telling AWS: *"If someone presents a token signed by GitHub, you can trust it."*

Think of it like adding a contact to your phone with their verified digital certificate — you're not sharing a password, you're just agreeing to recognise their signature.

### Step 3.1 — Navigate to Identity Providers

In the left sidebar, scroll down under **Access Management** and click **Identity providers**.

You'll see an empty table ("No resources to display") and an orange **Add provider** button.

![IAM Identity Providers page showing 0 providers and the Add provider button](images/5.png)

### Step 3.2 — Configure the OIDC Provider

Click **Add provider**. A form will appear. Fill it in exactly as follows:

**Provider type:** Select **OpenID Connect** *(not SAML)*

**Provider URL:**
```
https://token.actions.githubusercontent.com
```

After typing the URL, click the **Get thumbprint** button. AWS will:
- Connect to GitHub's server over HTTPS
- Download GitHub's SSL certificate
- Compute a SHA-1 fingerprint of the certificate
- Display it in the form automatically

You do not need to manually enter or verify the thumbprint — AWS handles this for you.

**Audience:**
```
sts.amazonaws.com
```

The audience tells GitHub: *"When you issue a token intended for AWS, set the audience claim to this value."* AWS will later verify this claim to make sure the token was issued specifically for AWS — not accidentally reused from a token meant for another service.

![Add Identity Provider form showing OpenID Connect selected, the GitHub URL entered, and sts.amazonaws.com as the audience](images/4.png)

### Step 3.3 — Submit and confirm

Scroll down and click **Add provider**.

You will be redirected back to the Identity Providers list. A **green success banner** will appear at the top saying the provider was added. The table now shows one entry:

| Group name | Type |
|---|---|
| token.actions.githubusercontent.com | OpenID Connect |

![Identity Providers page showing the green success banner and token.actions.githubusercontent.com listed as an OpenID Connect provider](images/6.png)

> **What you just did:** AWS now holds GitHub's verified certificate thumbprint on file. When a GitHub Actions job presents a JWT token, AWS can cryptographically verify it was genuinely issued by GitHub and has not been tampered with. No password was involved in establishing this trust — only maths.

---

## 🔑 Part 4 — Create the IAM Deployment Role

The identity provider tells AWS *who* to trust. The IAM Role tells AWS *what they're allowed to do* and *under what conditions*. This is where **Least Privilege** gets enforced.

### Step 4.1 — Navigate to Roles

From the green success banner on the Identity Providers page, click **Assign role** — or use the left sidebar and click **Roles** → **Create role**.

### Step 4.2 — Select Custom trust policy

On the "Select trusted entity" screen, you'll see four options:
- AWS service
- AWS account
- Web identity
- SAML 2.0 federation
- **Custom trust policy** ← Select this one

We use **Custom trust policy** (not "Web identity") because we need to add a precise `StringLike` condition that locks the role to your exact repository. The "Web identity" option doesn't give us the granular control we need for this.

![Create role screen showing Custom trust policy selected](images/8.png)

### Step 4.3 — Paste the trust policy JSON

A JSON editor will appear on the right side of the screen. **Clear everything in it** and paste the following trust policy. Then make **exactly two replacements**:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::YOUR_AWS_ACCOUNT_ID:oidc-provider/token.actions.githubusercontent.com"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "token.actions.githubusercontent.com:aud": "sts.amazonaws.com"
        },
        "StringLike": {
          "token.actions.githubusercontent.com:sub": "repo:YOUR_GITHUB_USERNAME/aws-oidc-lab:*"
        }
      }
    }
  ]
}
```

**Replace these two values:**

| Placeholder | Replace with | Example |
|---|---|---|
| `YOUR_AWS_ACCOUNT_ID` | Your 12-digit AWS account number | `367213325880` |
| `YOUR_GITHUB_USERNAME` | Your GitHub username | `CyberGracie` |

After replacement, line 6 should look like:
```
"Federated": "arn:aws:iam::367213325880:oidc-provider/token.actions.githubusercontent.com"
```

And line 15 should look like:
```
"token.actions.githubusercontent.com:sub": "repo:CyberGracie/aws-oidc-lab:*"
```

> **⚠️ Most common mistake:** Leaving the placeholder text unchanged. If AWS sees `YOUR_AWS_ACCOUNT_ID` as a literal string in the ARN, it will reject the policy with a "MalformedPolicyDocument" error.

**Understanding each field in the trust policy:**

| Field | What it does |
|---|---|
| `"Effect": "Allow"` | This statement grants permission (as opposed to denying it) |
| `"Principal" → "Federated"` | Specifies *who* can assume this role — in this case, anyone holding a valid JWT from the GitHub OIDC provider you created |
| `"Action": "sts:AssumeRoleWithWebIdentity"` | The specific action allowed — trading a web identity token for temporary AWS credentials |
| `"StringEquals" → ":aud"` | The token's audience claim must equal `sts.amazonaws.com` — prevents token replay from other services |
| `"StringLike" → ":sub"` | The token's subject claim must match your repo — blocks every other GitHub repo in the world |
| `:*` at the end of the sub | Wildcard allowing any branch or tag in your repo to trigger the workflow |

### Step 4.4 — Attach permissions

Click **Next**. On the permissions page, search for and attach:

```
AmazonS3FullAccess
```

Type `S3Full` in the search box, tick the checkbox next to `AmazonS3FullAccess`, and click **Next**.

> **Note:** In a real production environment you would never attach `FullAccess` policies. You'd create a custom policy with only the exact S3 actions your pipeline needs (e.g. `s3:PutObject` to a specific bucket). For this lab, `AmazonS3FullAccess` is fine.

### Step 4.5 — Name the role and create it

On the final review screen:

- **Role name:** `Oligeks-GitHub-Deployer`
- **Description:** `GitHub OIDC Deployment Role` *(optional but helpful)*

Review the trust policy JSON displayed below to confirm your replacements are correct, then click **Create role**.

![Role review screen showing the name Oligeks-GitHub-Deployer, the trust policy JSON with real account ID and repo name, and AmazonS3FullAccess attached](images/7.png)

### Step 4.6 — Copy the Role ARN

After the role is created you'll land on the role's detail page. A green banner confirms: **"Role Oligeks-GitHub-Deployer created."**

At the top of the summary section, you'll see the **ARN (Amazon Resource Name)**. Click the copy icon next to it. It will look like:

```
arn:aws:iam::367213325880:role/Oligeks-GitHub-Deployer
```

**Save this ARN.** You will paste it into your GitHub Actions workflow file in the next part.

![Role detail page showing the green success banner, the ARN copied tooltip, and AmazonS3FullAccess listed in the Permissions policies section](images/8_1.png)

---

## 🚀 Part 5 — Build the GitHub Actions Workflow

With the AWS side fully configured, you now create the workflow file that uses the OIDC role. This file is what actually runs in GitHub Actions every time you push code.

### Step 5.1 — Navigate to your repository

Go back to GitHub and open your `aws-oidc-lab` repository. Since it's a fresh empty repo, you'll see the quick setup screen.

![Empty aws-oidc-lab repository showing the quick setup screen and the creating a new file link](images/5_1.png)

Click **creating a new file**.

### Step 5.2 — Set the file path

In the file name field at the very top, type the **full path** including the folders:

```
.github/workflows/deploy.yml
```

As you type each `/`, GitHub automatically creates the folder structure. The file must live at this exact location — GitHub Actions only detects workflow files inside `.github/workflows/`.

### Step 5.3 — Paste the workflow YAML

Paste the following content into the editor, replacing the `role-to-assume` ARN with the one you copied in Step 4.6:

```yaml
name: Keyless AWS Deploy

on:
  push:

permissions:
  id-token: write   # Required — lets this job request a JWT from GitHub
  contents: read    # Required — lets actions/checkout clone the repo

jobs:
  AWSLogin:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Code
        uses: actions/checkout@v4

      - name: Configure AWS Credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::367213325880:role/Oligeks-GitHub-Deployer
          aws-region: us-east-1

      - name: Test AWS Access
        run: aws s3 ls
```

**Understanding every line of this workflow:**

| Section | What it does |
|---|---|
| `name: Keyless AWS Deploy` | The display name shown in the Actions tab |
| `on: push` | Triggers the workflow on every git push to any branch |
| `permissions: id-token: write` | **Critical** — without this, GitHub refuses to issue a JWT. The job will fail silently |
| `permissions: contents: read` | Allows `actions/checkout` to clone your repository code |
| `runs-on: ubuntu-latest` | Runs the job on a GitHub-hosted Ubuntu Linux runner |
| `actions/checkout@v4` | Clones your repo into the runner's filesystem |
| `aws-actions/configure-aws-credentials@v4` | The official AWS action that performs the OIDC token exchange |
| `role-to-assume` | The ARN of the role you created — this is the only AWS "credential" in the entire file |
| `aws-region` | Sets the default AWS region for all subsequent CLI commands |
| `aws s3 ls` | Lists all S3 buckets — proves the credential exchange succeeded |

![GitHub file editor showing the deploy.yml workflow with the correct path, permissions block, and role ARN filled in](images/3_1.png)

### Step 5.4 — Commit the file

Click **Commit changes** in the top-right corner. In the dialog that appears, leave "Commit directly to the `main` branch" selected and click **Commit changes** again.

> **What happens now:** Committing triggers the `on: push` event. GitHub Actions immediately queues a new workflow run. The OIDC handshake will happen in real time within seconds.

---

## ✅ Part 6 — Verify the Pipeline Succeeds

### Step 6.1 — Open the Actions tab

Click the **Actions** tab in your repository's top navigation bar. You should see:

- Your workflow listed as **"Keyless AWS Deploy"** on the left
- One workflow run called **"Create deploy.yml"** with a green checkmark ✅
- Run time of approximately 15 seconds

![GitHub Actions tab showing the Keyless AWS Deploy workflow with a green checkmark and 15s completion time](images/2.png)

### Step 6.2 — Inspect the run summary

Click on the workflow run to open the summary page. You'll see:

- **Status:** Success
- **Total duration:** ~15s
- **AWSLogin** job shown with a green checkmark
- An **Annotations** section with a yellow warning

![Workflow run summary showing Status: Success, AWSLogin job with green checkmark, and the Node.js deprecation annotation](images/error.png)

> **About the yellow warning:** This is a Node.js deprecation notice from GitHub, not an error with your setup. It says the actions you're using (`actions/checkout@v4`, `configure-aws-credentials@v4`) run on Node.js 20, which GitHub is phasing out. Your lab works perfectly — this warning has **zero impact** on functionality. It can be resolved later by pinning to newer action versions when they become available.

### Step 6.3 — What a successful run proves

The fact that `aws s3 ls` ran successfully inside the GitHub Actions job without any AWS keys stored in GitHub Secrets proves that:

1. ✅ GitHub issued a signed JWT to the job
2. ✅ AWS received the JWT and validated it against your OIDC provider
3. ✅ The trust policy conditions matched (`aud` = `sts.amazonaws.com`, `sub` = `repo:CyberGracie/aws-oidc-lab:*`)
4. ✅ AWS issued temporary credentials to the job
5. ✅ The job used those credentials to call `aws s3 ls`
6. ✅ The credentials expired automatically when the job finished

**No long-lived credentials exist anywhere in this architecture.**

---

## 📊 Understanding the Results

### What you built

```
GitHub Repository (CyberGracie/aws-oidc-lab)
│
├── .github/
│   └── workflows/
│       └── deploy.yml          ← Triggers on push, uses OIDC
│
└── (your application code)

AWS Account (367213325880)
│
├── IAM → Identity Providers
│   └── token.actions.githubusercontent.com  ← GitHub's verified certificate
│
└── IAM → Roles
    └── Oligeks-GitHub-Deployer
        ├── Trust policy: Only repo CyberGracie/aws-oidc-lab can assume this
        └── Permissions: AmazonS3FullAccess
```

### The security properties of this architecture

**Temporal security:** Credentials expire in 1 hour. Even if an attacker somehow intercepted the temporary credentials mid-job, they'd have at most 1 hour of access — compared to permanent access with stolen long-lived keys.

**Scope binding:** The `StringLike` condition on the `sub` claim means the trust is bound to your specific repository. If someone forks your repo, their fork has a different `sub` claim (`repo:attacker/aws-oidc-lab:*`) and cannot assume your role.

**No secret surface area:** There are literally no secrets to leak. You can publish your entire `.github/workflows/` folder publicly — including the role ARN — and no one gains any unauthorised access, because the role only accepts tokens from your GitHub repo.

**Auditability:** Every time the role is assumed, AWS CloudTrail logs the event with the full JWT claims. You can see exactly which branch, which commit, and which workflow triggered each credential issuance.

---

## 📚 Key Concepts Glossary

| Term | Definition |
|---|---|
| **OIDC** | OpenID Connect — an identity protocol that allows systems to verify identity using cryptographically signed tokens instead of passwords |
| **JWT** | JSON Web Token — a signed, self-contained token that carries identity claims (who you are, what you're allowed to do, when it expires) |
| **IAM** | Identity and Access Management — AWS's service for controlling who can do what in your account |
| **Identity Provider (IdP)** | A trusted system that issues and signs identity tokens. In this lab, GitHub is the IdP |
| **STS** | AWS Security Token Service — the AWS API that issues short-lived temporary credentials in exchange for identity tokens |
| **AssumeRoleWithWebIdentity** | The specific STS action that trades a third-party identity token (like a GitHub JWT) for temporary AWS credentials |
| **Trust Policy** | The JSON document attached to an IAM role that defines *who* is allowed to assume it and *under what conditions* |
| **ARN** | Amazon Resource Name — a unique identifier for every AWS resource, in the format `arn:aws:service::account-id:resource` |
| **Least Privilege** | A security principle: grant only the minimum permissions needed to perform a specific task, and nothing more |
| **Zero Trust** | A security model where nothing is trusted by default — every access request must be verified, regardless of where it comes from |

---

## 🔭 What's Next

Now that the keyless foundation is working, here are ways to build on it:

### Harden the trust policy
Replace the `:*` branch wildcard with a specific branch to limit deployments to main only:
```json
"token.actions.githubusercontent.com:sub": "repo:CyberGracie/aws-oidc-lab:ref:refs/heads/main"
```

### Replace `AmazonS3FullAccess` with a least-privilege policy
Create a custom policy that only allows operations your pipeline actually needs:
```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": ["s3:PutObject", "s3:GetObject"],
    "Resource": "arn:aws:s3:::your-specific-bucket/*"
  }]
}
```

### Add a real deployment step
Replace `aws s3 ls` with an actual deployment — upload a built application to S3, deploy to ECS, or trigger a CloudFormation stack update.

### Add environment protection rules
In GitHub repository Settings → Environments, create a `production` environment with required reviewers. Add `environment: production` to your workflow job. GitHub will require a human to approve the deployment before the OIDC token is issued.

---

## 📸 Screenshot Index

| Image | What it shows | Lab step |
|---|---|---|
| `images/1.png` | Creating the GitHub repository | Part 1 |
| `images/2_1.png` | IAM Dashboard with security status | Part 2 |
| `images/3.png` | AWS Console home, navigating to IAM | Part 2 |
| `images/5.png` | Identity Providers page before adding GitHub | Part 3 |
| `images/4.png` | Add Identity Provider form filled in | Part 3 |
| `images/6.png` | Identity Providers page after GitHub added | Part 3 |
| `images/8.png` | Custom trust policy editor with JSON | Part 4 |
| `images/7.png` | Role review screen before creating | Part 4 |
| `images/8_1.png` | Role created with ARN copied | Part 4 |
| `images/5_1.png` | Empty repository quick setup screen | Part 5 |
| `images/3_1.png` | deploy.yml being written in GitHub editor | Part 5 |
| `images/2.png` | Actions tab showing successful workflow run | Part 6 |
| `images/error.png` | Workflow run summary — Success + Node.js warning | Part 6 |

---

## 🙌 About This Lab

This lab was completed as part of the **Oligeks Tech Zero-Trust Security** series. The goal is to demonstrate that modern cloud deployments do not require any long-lived credentials — making the $10,000 incident described at the top of this README permanently impossible.

**Stack used:**
- AWS IAM (Identity Provider + Role)
- AWS STS (AssumeRoleWithWebIdentity)
- GitHub Actions (OIDC token flow)
- GitHub repository (trust anchor)

**Author:** CyberGracie  
**Date completed:** May 2026
