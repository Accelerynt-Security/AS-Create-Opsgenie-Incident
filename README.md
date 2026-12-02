# AS-Create-Opsgenie-Incident

Author: Accelerynt

For any technical questions, please contact [info@accelerynt.com](mailto:info@accelerynt.com)

This playbook is intended to be run from a Microsoft Sentinel incident. It will create either an incident or an alert in Opsgenie containing the incident title, description, status, a link back to the incident, and a priority mapped from the incident severity.

![Opsgenie_Demo_1](Images/Opsgenie_Demo_1.png)

This playbook maps Microsoft Sentinel incident severity to Opsgenie incident/alert priority like so:

| **Microsoft Sentinel** | **Opsgenie** |
| --- | --- |
| High | P2 - High |
| Medium | P3 - Moderate |
| Low | P4 - Low |
| Informational | P5 - Informational |

> [!NOTE]
> Estimated Time to Complete: 15 minutes

> [!TIP]
> Required deployment variables are noted throughout. Reviewing the deployment page and filling out fields as you proceed is recommended.

#

### Requirements

The following items are required under the template settings during deployment:

* **Opsgenie API Key** - the API key for an Opsgenie API integration. [Documentation link](#create-an-opsgenie-api-integration)
* **Azure Key Vault Secret** - this will be used to store your Opsgenie API key. [Documentation link](#create-an-azure-key-vault-secret)

> [!NOTE]
> Creating Opsgenie [incidents](https://docs.opsgenie.com/docs/incident-api) requires a Standard or Enterprise plan. This is not a requirement for creating Opsgenie [alerts](https://docs.opsgenie.com/docs/alert-api). Structurally, incident and alert objects are nearly identical in Opsgenie, and either works well with Microsoft Sentinel incident data. If you are using a trial account, select the alert endpoint during deployment.

#

### Setup

#### Create an Opsgenie API Integration

From your Opsgenie account, select the "**Teams**" tab, and then click "**Add Team**".

![opsgenie_setup_1](Images/opsgenie_setup_1.png)

Enter "**Microsoft Sentinel**" in the name field and add an optional description, then click "**Add team**".

![opsgenie_setup_2](Images/opsgenie_setup_2.png)

From the newly created team page, navigate to "**Integrations**" from the left menu blade, then click "**Add integration**".

![opsgenie_setup_3](Images/opsgenie_setup_3.png)

Although there are pre-built integration apps for Microsoft Azure, there is currently not one for Microsoft Sentinel, therefore the "**API**" integration must be selected.

![opsgenie_setup_4](Images/opsgenie_setup_4.png)

Copy the "**API Key**" that is generated, as it will be stored in Azure Key Vault, then click "**Save integration**".

![opsgenie_setup_5](Images/opsgenie_setup_5.png)

#### Create an Azure Key Vault Secret

> [!NOTE]
> If you have already created the **opsgenie-api-key** secret, you may skip this step.

Navigate to the Azure Key Vaults page: https://portal.azure.com/#view/HubsExtension/BrowseResource/resourceType/Microsoft.KeyVault%2Fvaults

Navigate to an existing Key Vault or create a new one. From the Key Vault overview page, click the "**Secrets**" menu option, found under the "**Settings**" section. Click "**Generate/Import**".

![Opsgenie_Key_Vault_1](Images/Opsgenie_Key_Vault_1.png)

Choose a name for the secret, such as "**opsgenie-api-key**", and enter the Opsgenie API key copied in the [previous section](#create-an-opsgenie-api-integration) in the "**Value**" field. Enter the key only, without a "GenieKey" prefix. All other settings can be left as is. Click "**Create**".

![Opsgenie_Key_Vault_2](Images/Opsgenie_Key_Vault_2.png)

> [!IMPORTANT]
> Your Key Vault must be configured with the **Azure role-based access control (RBAC)** permission model. The automated role assignment performed by this template requires the RBAC model; Vault Access Policies (legacy) are not supported by the automated deployment. To switch a Key Vault from Access Policies to RBAC, navigate to the "**Access configuration**" menu option under the "**Settings**" section and select "**Azure role-based access control**". Existing secrets, keys, and certificates are not affected by this change.

> [!WARNING]
> Switching a Key Vault from Access Policies to RBAC invalidates all existing access policies on that Key Vault. Any other application or user relying on those policies will lose access until equivalent role assignments are created. If the Key Vault is shared, create a new Key Vault for this playbook instead.

#

### Deployment

This single deployment creates the Microsoft Sentinel and Key Vault API connections, the Logic App, and the required role assignment. Both API connections authenticate with the Logic App's managed identity, so no connections need to be authorized after deployment.

[![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2FAccelerynt-Security%2FAS-Create-Opsgenie-Incident%2Fmain%2Fazuredeploy.json)
[![Deploy to Azure Gov](https://aka.ms/deploytoazuregovbutton)](https://portal.azure.us/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2FAccelerynt-Security%2FAS-Create-Opsgenie-Incident%2Fmain%2Fazuredeploy.json)

Click the "**Deploy to Azure**" button and it will bring you to the custom deployment template.

In the **Project details** section:

* Select the **Subscription** and **Resource group** from the dropdown boxes you would like the playbook deployed to.

In the **Instance details** section:

* **Playbook Name**: This can be left as "**AS-Create-Opsgenie-Incident**" or you may change it.
* **Key Vault Name**: Enter the name of the Key Vault referenced in [Create an Azure Key Vault Secret](#create-an-azure-key-vault-secret).
* **Key Vault Resource Group**: Enter the resource group containing the Key Vault. The Key Vault must be in the same subscription as the playbook.
* **Key Vault Secret Name**: This can be left as "**opsgenie-api-key**" or changed to match the secret name you used.
* **Opsgenie Endpoint**: This can be left as "**/v1/incidents/create**" if mapping Microsoft Sentinel incidents to Opsgenie incidents, or changed to "**/v2/alerts**" if mapping Microsoft Sentinel incidents to Opsgenie alerts. This can be changed later by editing the **OpsgenieEndpoint** variable in the Logic App's **Initialize_Variables** action.

Towards the bottom, click on "**Review + create**".

![Opsgenie_Deploy_1](Images/Opsgenie_Deploy_1.png)

Once the resources have validated, click on "**Create**".

![Opsgenie_Deploy_2](Images/Opsgenie_Deploy_2.png)

The resources should take around a minute to deploy. Once the deployment is complete, you can expand the "**Deployment details**" section to view them.

![Opsgenie_Deploy_3](Images/Opsgenie_Deploy_3.png)

#

### Role Assignments

The following role assignment is created automatically by this deployment:

| Resource | Role | Purpose |
| --- | --- | --- |
| Azure Key Vault | **Key Vault Secrets User** | Allows the Logic App to retrieve the Opsgenie API key |

> [!IMPORTANT]
> The role assignment may take some time to propagate. If your Logic App is not running successfully immediately after deployment, please allow up to 10 minutes before retrying.

> [!NOTE]
> The user performing the deployment must hold the **Owner** role, or **Contributor** together with **User Access Administrator**, on the resource group containing the Key Vault, along with permission to deploy resources to the selected resource group. Most customers deploying Sentinel playbooks already have this level of access.

#

### Initial Run

This playbook is deployed in a **Disabled** state. After waiting for the role assignment to propagate, navigate to the Logic App overview page and click "**Enable**" to activate the playbook.

To test the playbook, open any incident in Microsoft Sentinel, select "**Actions**" > "**Run playbook**", and click "**Run**" next to the playbook. Then view the run from the Logic App's run history and verify that all steps completed successfully and that the incident or alert appears in Opsgenie.

#

### Running the Playbook

To run this playbook automatically on incidents in Microsoft Sentinel, navigate to "**Automation**" under "**Configuration**" in the left-hand menu.

Click the "**Create**" button and select the "**Automation Rule**" option from the dropdown.

**1)** Enter a name for the automation rule.

**2)** Then stipulate the conditions for which you would like a Microsoft Sentinel incident to be sent to Opsgenie.

**3)** Select the "**Run Playbook**" option under the "**Actions**" section.

**4)** Then select the name of the playbook that was just deployed from this page.

**5)** Review the default values under the "**Rule expiration**" and "**Order**" sections, then click "**Apply**".

Once this saves, your new integration should run automatically.

> [!NOTE]
> If the playbook appears greyed out in the dropdown, Microsoft Sentinel has not yet been granted permission to run playbooks in its resource group. Click "**Manage playbook permissions**" and select the resource group the playbook was deployed to.

#

### Troubleshooting

**Deployment fails at the Key Vault role assignment:**
* Verify **Key Vault Resource Group** is correct and that the Key Vault is in the same subscription as the playbook.
* The deploying principal needs `Microsoft.Authorization/roleAssignments/write` on the Key Vault (e.g., Owner or User Access Administrator), along with permission to create deployments in the Key Vault's resource group.

**Logic App fails at "Get_secret" step:**
* Verify the Key Vault name and secret name are correct.
* Role assignment may still be propagating. Wait up to 10 minutes after deployment before retrying.
* Verify the Key Vault is configured for **Azure RBAC**. If it's on the legacy Access Policy model, the automated role assignment won't apply; either switch to RBAC from the Key Vault's "Access configuration" blade, or grant the Logic App's managed identity **Get** secret access manually via an Access Policy.

**Logic App fails at "HTTP - Create Opsgenie incident" step:**
* A 401 or 403 response means the API key was rejected. Verify the value stored in Key Vault is the API key for the intended Opsgenie integration, with no extra spaces or line breaks, and that the integration is enabled. See [Create an Opsgenie API Integration](#create-an-opsgenie-api-integration).
* A 403 response on the "**/v1/incidents/create**" endpoint can also mean your Opsgenie plan does not include incidents. Change the **OpsgenieEndpoint** variable in the Logic App's **Initialize_Variables** action to "**/v2/alerts**".
* Check that the Opsgenie API endpoint (`https://api.opsgenie.com`) is accessible.

**Playbook does not run when an incident is created:**
* Verify the Logic App has been enabled. It is deployed in a **Disabled** state.
* Verify an automation rule is configured to run the playbook and that its conditions match the incident. See [Running the Playbook](#running-the-playbook).