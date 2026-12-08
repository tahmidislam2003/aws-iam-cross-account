# AWS IAM Cross-Account Access

Terraform-deployed cross-account IAM role allowing a SecurityAccount to assume a read-only audit role in a WorkloadAccount. Trust policy requires an ExternalId and MFA as conditions.

---

## Architecture

```mermaid
graph LR
    subgraph sec["SecurityAccount — 381149551562"]
        A[admin IAM user]
    end

    subgraph work["WorkloadAccount — 943193395057"]
        B[SecurityAuditRole<br/>Trust policy requires:<br/>ExternalId = security-audit-2026<br/>MFA = true]
        C[SecurityAudit Policy<br/>AWS-managed · read-only]
        D[OrganizationAccountAccessRole<br/>full admin · used by Terraform to deploy]
        B -->|attached| C
        D -.->|used to create| B
    end

    A -->|sts:AssumeRole + ExternalId| B
    A -->|Terraform: sts:AssumeRole| D
```

---

## Overview

This project sets up cross-account role assumption between two AWS accounts in an Organization — a common pattern in enterprise AWS environments where a central security account needs read-only access to workload accounts for auditing.

The SecurityAccount (management) assumes a role in the WorkloadAccount (member). The role has two conditions on the trust policy: an ExternalId (the pattern AWS uses to prevent confused deputy attacks in third-party access) and an MFA requirement. The attached policy is AWS-managed SecurityAudit — read access to security configuration metadata, no write permissions.

Everything is deployed with Terraform.

---

## AWS account setup

| Account | ID | Role |
|---|---|---|
| SecurityAccount | 381149551562 | Management account, where the `admin` IAM user lives |
| WorkloadAccount | 943193395057 | Member account, where `SecurityAuditRole` is created |

Terraform accesses the WorkloadAccount by assuming `OrganizationAccountAccessRole` — a role AWS Organizations creates automatically in member accounts, trusted by the management account. This is the bootstrap mechanism.

---

## Terraform files

```
terraform/
├── main.tf        # Provider config — two AWS providers (security + workload aliases)
├── iam_role.tf    # SecurityAuditRole with trust policy conditions
└── outputs.tf     # Role ARN and ExternalId outputs
```

### Provider configuration (`main.tf`)

Two providers, both in us-east-1. The `workload` provider assumes `OrganizationAccountAccessRole` to deploy resources in the WorkloadAccount:

```hcl
provider "aws" {
  region = "us-east-1"
  alias  = "security"
}

provider "aws" {
  region = "us-east-1"
  alias  = "workload"

  assume_role {
    role_arn = "arn:aws:iam::943193395057:role/OrganizationAccountAccessRole"
  }
}
```

### IAM role with trust policy (`iam_role.tf`)

The trust policy on `SecurityAuditRole` has two conditions that must both be true for `sts:AssumeRole` to succeed:

```hcl
resource "aws_iam_role" "security_audit_role" {
  provider = aws.workload
  name     = "SecurityAuditRole"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect = "Allow"
      Principal = {
        AWS = "arn:aws:iam::${data.aws_caller_identity.security.account_id}:root"
      }
      Action = "sts:AssumeRole"
      Condition = {
        StringEquals = {
          "sts:ExternalId" = "security-audit-2026"
        }
        Bool = {
          "aws:MultiFactorAuthPresent" = "true"
        }
      }
    }]
  })
}

resource "aws_iam_role_policy_attachment" "security_audit_policy" {
  provider   = aws.workload
  role       = aws_iam_role.security_audit_role.name
  policy_arn = "arn:aws:iam::aws:policy/SecurityAudit"
}
```

---

## Security controls

### ExternalId — confused deputy mitigation

The confused deputy problem happens when a third-party service that accesses many customers' accounts is tricked into assuming one customer's role on behalf of another customer. A unique ExternalId, generated and controlled by the third party, prevents this. The caller must pass it with `--external-id`; if it doesn't match, the assume-role call fails.

The ExternalId is an identifier, not a secret — AWS shows it to anyone who can view the role. In this lab both accounts are mine, so there is no third party in the middle; I implemented the condition to practice the pattern. In production it belongs on roles assumed by external vendors, using a unique UUID per vendor.

### MFA condition

`aws:MultiFactorAuthPresent = true` means the caller must have authenticated with MFA. A long-lived access key alone won't satisfy this condition, so leaked keys by themselves can't assume the role.

**Status: configured, not validated.** I added this condition after my initial successful assume-role test, and the `admin` user did not have an MFA device registered, so I never assumed the role with MFA. To validate it, I would register a virtual MFA device on the caller and confirm that an assume-role request without `--serial-number`/`--token-code` is denied and one with them succeeds.

### SecurityAudit policy — read-only

The AWS-managed SecurityAudit policy grants read access to security configuration metadata across AWS services, with no write permissions. Verified by testing:
- `aws iam list-users` → succeeds (empty list — the WorkloadAccount has no IAM users)
- `aws iam create-user` → AccessDenied

---

## Assume role command (verified before the MFA condition was added)

```bash
aws sts assume-role \
  --role-arn arn:aws:iam::943193395057:role/SecurityAuditRole \
  --role-session-name SecurityAuditSession \
  --external-id security-audit-2026
```

This returned temporary credentials (AccessKeyId, SecretAccessKey, SessionToken) used to make read-only API calls in the WorkloadAccount.

With the MFA condition in place, the caller would also need an MFA device and two extra flags (not tested in this lab):

```bash
  --serial-number arn:aws:iam::381149551562:mfa/<device-name> \
  --token-code <MFA_CODE>
```

---

## Screenshots

### 1. IAM admin user created
![Admin user](screenshots/Admin_User.png)

The `admin` IAM user in SecurityAccount with AdministratorAccess. This is the user that runs Terraform and assumes the audit role. Not using root for anything after initial setup.

---

### 2. MFA enabled on root
![MFA](screenshots/MFA.png)

MFA enabled on the SecurityAccount root user, with no root access keys. Root account access is the highest-risk vector in AWS. (The WorkloadAccount's root user, created through Organizations, did not have MFA — a later Prowler scan flagged it as critical.)

---

### 3. Zero-spend budget set
![Zero cost](screenshots/zero_cost.png)

AWS Budgets zero-spend alert configured to catch unexpected charges. Running Terraform in a lab account means you can accidentally leave resources running. A cost alarm is a safety net.

---

### 4. Both accounts in AWS Organizations
![Organization accounts](screenshots/Organization_Accounts.png)

SecurityAccount (management) and WorkloadAccount (member) in the same Organization. The Organization structure is what allows Terraform to use `OrganizationAccountAccessRole` to bootstrap into the WorkloadAccount.

---

### 5. Access keys created
![Access keys](screenshots/access_keys.png)

Access keys for the `admin` IAM user, configured as the `default` CLI profile and used by Terraform and the AWS CLI to authenticate from the SecurityAccount side. The secret is blurred, and the key has since been deleted along with the user.

---

### 6. SecurityAuditRole created
![Role creation](screenshots/Role_creation.png)

`SecurityAuditRole` visible in the WorkloadAccount IAM console after `terraform apply`. Terraform deployed this role using the `workload` provider alias, which authenticated via `OrganizationAccountAccessRole`.

---

### 7. Trust policy — ExternalId and MFA conditions
![Trust policy](screenshots/Trust_policy.png)

The trust policy on `SecurityAuditRole` as it appears in the console. Both conditions are visible: `sts:ExternalId` set to `security-audit-2026` and `aws:MultiFactorAuthPresent` set to `true`. Both must pass for an assume-role call to succeed.

---

### 8. SecurityAudit policy attached
![Policy attached](screenshots/Policy_attached.png)

AWS-managed `SecurityAudit` policy attached to the role. This grants read access to security configuration across AWS services. No inline or customer-managed policies. Tradeoff: AWS maintains this policy and updates it on its own schedule, so in production I'd review it or write a scoped custom policy.

---

### 9. Role assumption successful — temporary credentials returned
![Assume role success](screenshots/Assume_Role_Success.png)

Output of the `aws sts assume-role` command (run with the ExternalId, before the MFA condition was added). The response contains temporary `AccessKeyId`, `SecretAccessKey`, and `SessionToken` that expired after one hour; these credentials are long expired and the account has since been closed.

---

### 10. Assumed role identity confirmed
![Assumed role identity](screenshots/assumed_role_identity.png)

`aws sts get-caller-identity` run using the temporary credentials. The response shows the assumed role ARN and session name (`SecurityAuditSession`), confirming the credentials are scoped to the WorkloadAccount role rather than the SecurityAccount user.

---

### 11. Read-only access verified
![Read only proof](screenshots/read_only_proof.png)

Two API calls using the assumed role credentials:
- `aws iam list-users` → returns an empty user list (read permitted)
- `aws iam create-user` → AccessDenied (write blocked)

This confirms the SecurityAudit policy is working as expected and the role cannot be used to make changes in the WorkloadAccount.

---

## Skills demonstrated

- AWS Organizations and cross-account architecture
- IAM role trust policies and the assume-role flow
- Confused deputy attack and ExternalId mitigation
- MFA as an IAM trust-policy condition (configured)
- Least privilege with AWS-managed policies
- Terraform multi-provider pattern for cross-account deployment
- STS temporary credentials and session scoping
- CLI-based role assumption and verification

---

## Known gaps and what I'd change in production

- **MFA condition not validated** — test that requests fail without MFA and succeed with it.
- **Human access via an IAM user with long-term access keys** — use IAM Identity Center (SSO) with short-lived credentials instead.
- **Management account doubled as the security account** — keep the management account minimal and use a dedicated security tooling account.
- **`OrganizationAccountAccessRole` left with full admin** (flagged by Prowler) — replace with a scoped deployment role.
- **Trust policy principal is the whole account (`:root`)** — narrow it to a specific security-team role ARN.

