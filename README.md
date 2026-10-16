# Azure DevOps → Azure OIDC Federation: High-Level Steps


## Phase 1: Initial Configuration (One-Time Setup)
---
***Step 1: Create Azure Resource Manager Service Connection***
> In Azure DevOps, create a service connection and select **Workload Identity Federation (Automatic)** or the applicable manual configuration.

***Step 2: Configure Federated Identity Credential (FIC)***
> In Microsoft Entra ID, establish trust between Azure DevOps and the target identity using the required `Issuer`, `Subject`, and `Audience` values.

***Step 3: Assign Azure RBAC Permissions***
> Assign the required role, such as Contributor or Reader, to the target identity at the appropriate scope (subscription, resource group, or resource).

## Phase 2: Runtime Authentication (Every Pipeline Run)

***Step 4: Execute the Azure DevOps Pipeline***
> The YAML pipeline starts and uses the configured Azure Resource Manager service connection.

***Step 5: Obtain the OIDC JWT***
> Azure DevOps issues a signed, short-lived OIDC identity token containing claims such as `iss`, `sub`, and `aud`.

***Step 6: Validate Federated Trust***
> Microsoft Entra ID validates the token against the configured Federated Identity Credential. The required issuer, subject, and audience must match.

***Step 7: Issue the Azure Access Token***
> After successful validation, Microsoft Entra ID issues a short-lived Azure access token for accessing Azure APIs.

## Phase 3: Authorization and Resource Access

***Step 8: Send Request to Azure Resource Manager (ARM)***
> The pipeline uses the Azure access token to execute Azure CLI commands, Terraform operations, or deployment tasks.

***Step 9: Evaluate Azure RBAC Permissions***
> Azure checks whether the identity has the required permissions for the requested operation and scope. Applicable policies and deny assignments can also affect access.

***Step 10: Perform the Resource Operation***
> - **Authorized:** The requested operation proceeds, subject to other applicable restrictions.
> - **Unauthorized:** The request fails with an authorization error.

---

## Complete Flow to Remember
```
Service Connection + Federated Credential + RBAC Setup
    ↓
Pipeline Execution
    ↓
OIDC JWT Issued by Azure DevOps
    ↓
Microsoft Entra ID Validates Federation
    ↓
Azure Access Token Issued
    ↓
Azure Resource Manager (ARM)
    ↓
Azure RBAC Authorization Check
    ↓
Azure Resource Operation
```

## Interview Key Point

OIDC federation establishes **authentication and trust** without requiring a long-lived client secret. Azure RBAC controls **authorization and resource permissions**.

<img width="753" height="589" alt="Screenshot 2026-10-16 122739" src="https://github.com/user-attachments/assets/7a4c90fa-42c8-4a51-823a-ca9fac83b3af" />

---

<img width="1536" height="1024" alt="Azure DevOps to Azure OIDC Flow" src="https://github.com/user-attachments/assets/5bc0a874-165f-4204-8443-6c184ab3951d" />

---

<img width="1024" height="1536" alt="Azure DevOps to Azure OIDC Flow (1)" src="https://github.com/user-attachments/assets/40bcb899-3484-4604-8de2-e4f042f9078b" />
