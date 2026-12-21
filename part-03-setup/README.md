# Part 3: setting up Microsoft Perception

Blog post: [Setting it up, step by step](https://cloud-secure.ai/microsoft-perception-part-3/)

## What the setup account needs

- **Security Administrator** in Microsoft Entra ID, active (not just eligible).
- **Owner** on the Azure subscription that will bill Perception. Contributor plus User Access Administrator was not enough in our lab: the subscription did not appear in the setup list until the account had Owner.

Assign Owner for setup only: active, time-bound, and with a condition that blocks further privileged role assignments. Remove it when setup is done.

## Create a dedicated resource group

Create it **before** you open the setup wizard. The wizard did not pick up a resource group created while it was open; we had to reload it.

```bash
az account set --subscription "<subscription-id>"
az group create --name "rg-perception" --location "northeurope"
```

## Checklist

1. Agree every Defender unified RBAC workload activation with the owner of that workload.
2. Set a Perception budget (Cost management > Cost & usage > Perception > Manage budgets) before adding agents. Budgets alert; they do not stop usage, and cost data can lag by 8 to 24 hours.
3. Confirm you can actually see Perception costs. On partner-billed subscriptions, cost views may be turned off for the customer.
4. Set automatic triage to Off until you have tested the agents by hand.
5. After adding agents, review what setup created: one agent identity and one dedicated Defender role per agent, and the "Perception agent device access" group assigned to every device group. Check for duplicate groups.

## Check the subscription role assignments

```bash
az role assignment list --scope "/subscriptions/<subscription-id>" \
  --query "[?roleDefinitionName=='Owner'].{principal:principalName, type:principalType}" -o table
```

---
Seán O'Farrell, [cloud-secure.ai](https://cloud-secure.ai/)
