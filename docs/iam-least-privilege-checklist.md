# IAM Least-Privilege Audit Checklist

Over-privileged roles and stale service accounts remain the fastest path to lateral movement in cloud environments. Use this checklist during quarterly access reviews or before promoting a workload to production.

## 1. Identity & Credential Hygiene

- Verify that root or global admin accounts have phishing-resistant MFA enabled and zero active long-lived API access keys.
- Flag any human user account with static access keys older than 90 days and migrate workflows to short-lived federated sessions (SSO / OIDC).
- Audit dormant identities that have not authenticated in the last 60 days and disable them before permanent deletion.

## 2. Policy Scope & Wildcard Review

Check inline and managed policies for high-risk wildcard combinations:

| Risk Pattern | Why It Matters | Safer Replacement |
| :--- | :--- | :--- |
| `Action: "*"` on `Resource: "*"` | Full account takeover if credentials leak | Restrict to explicit service actions and scoped resource ARNs |
| `iam:PassRole` with wildcard resource | Allows privilege escalation by attaching higher-privileged roles to compute | Constrain `Resource` to approved role paths and add `iam:PassedToService` conditions |
| Broad `AssumeRole` trust policies | Allows unintended cross-account or workload assumption | Require explicit principal ARNs and `ExternalId` or condition keys |

## 3. Guardrails & Monitoring

- Enforce permission boundaries or organization-level Service Control Policies (SCPs) to block disabling audit logs or security services.
- Route IAM policy modification events (`CreatePolicyVersion`, `PutRolePolicy`, `UpdateAssumeRolePolicy`) into real-time SIEM alerts.
- Review access analyzer findings weekly to identify public buckets, shared KMS keys, or unused cross-account trusts.
