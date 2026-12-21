# Part 6: the red team maps the attack paths

Blog post: coming soon.

The Recon Agent needs read access to Microsoft Graph and to the Azure subscriptions it maps. Microsoft provides a PowerShell script that grants these to the agent's identity, on the [Recon Agent page on Microsoft Learn](https://learn.microsoft.com/en-us/security/agentic-security/recon-agent) (Assign access). Use Microsoft's current version of the script rather than a copy, because the permission set may change.

## What the script grants (from our lab run)

Microsoft Graph application permissions, assigned to the agent identity:

- Application.Read.All
- AuditLog.Read.All
- DelegatedPermissionGrant.Read.All
- GroupMember.Read.All
- Organization.Read.All
- Policy.Read.All
- RoleManagement.Read.Directory
- User.Read.All

Azure roles on the subscription:

- Reader
- Key Vault Reader
- Log Analytics Reader
- Security Reader

The account that runs the script needs **Privileged Role Administrator** in Entra ID (to grant the Graph permissions) and `Microsoft.Authorization/roleAssignments/write` on the subscription. Assign the permissions to the **agent identity**, not the agent user.

## Check what was granted

```bash
# Azure roles held by the agent identity on the subscription
az role assignment list --assignee "<agent-object-id>" \
  --scope "/subscriptions/<subscription-id>" -o table

# Microsoft Graph application permissions held by the agent identity
az rest --method GET \
  --url "https://graph.microsoft.com/v1.0/servicePrincipals/<agent-object-id>/appRoleAssignments" \
  --query "value[].{resource:resourceDisplayName, appRoleId:appRoleId}" -o table
```

## Review these permissions

Tenant-wide read access to applications, policies, role assignments and audit logs is exactly what an attacker wants. Treat the agent identity as a privileged identity: limit who can run the Recon Agent, review it with your other privileged identities, and remove the permissions when you stop using the agent.

---
Seán O'Farrell, [cloud-secure.ai](https://cloud-secure.ai/)
