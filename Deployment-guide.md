- Deployment Guide
    - [Prerequisites](#prerequisites) 
    - [Steps](#Deployment-Steps)
        - [Deploy to Azure subscription](#1-deploy-to-your-azure-subscription)
        - [Set-up Authentication](#3-set-up-authentication)
        - [Add Permissions to your app](#4-add-permissions-to-your-app)
        - [Create the Teams app packages](#5-create-the-teams-app-packages)
        - [Install the apps in Microsoft Teams](#6-install-the-apps-in-microsoft-teams)
- - -

# Prerequisites

To begin, you will need: 
* An Azure subscription where you can create the following kinds of resources:  
    * App Service
    * App Service Plan
    * Managed Identity
    
* An role to assign roles in Azure RBAC. To check if you have permission to do this, 
    * Goto the subscription page in Azure portal. Then, goto Access Control(IAM) and click on `View my access` button.
    * Click on your `role` and in search permissions text box, search for `Microsoft.Authorization/roleAssignments/Write`.
    * If your current role does not have the permission, then you can grant yourself the built in role `User Access Administrator` or create a custom role.
    * Please follow this [link](https://docs.microsoft.com/en-us/azure/role-based-access-control/custom-roles#steps-to-create-a-custom-role) to create a custom role. Use this action `Microsoft.Authorization/roleAssignments/Write` in the custom role to assign roles in Azure RBAC.
* A team with the users who will be sending messages with this app. (You can add or remove team members later!)
* A copy of the Company Communicator app GitHub repo (https://github.com/OfficeDev/microsoft-teams-company-communicator-app)

> **NOTE:** If you plan to use a custom domain name instead of relying on Azure Front Door, read the instructions [here](Custom-domain-option) first.

- - -

# Deployment Steps

## 1. Register Azure AD application

Register three Azure AD application in your tenant's directory: one for the approvals hub and another for the notification bot app.

1. Log in to the Azure Portal for your subscription, and go to the App registrations blade.

2. Click **New registration** to create an Azure AD application.

* **Name:** Name of your Teams App - if you are following the template for a default deployment, we recommend "Approvals Hub".

* **Supported account types:** Select "Accounts in any organizational directory (Any Azure AD directory - Multitenant)" (refer image below).

* Leave the "Redirect URI" field blank for now.

![](Images/register%20an%20app.png)

3. Click **Register** to complete the registration.

4. When the app is registered, you'll be taken to the app's "Overview" page. Copy the **Application (client) ID**; we will need it later. Verify that the "Supported account types" is set to Multiple organizations.

![](Images/app%20client%20id.png)

5. On the side rail in the Manage section, navigate to the **"Certificates & secrets"** section. In the Client secrets section, click on **"+ New client secret"**. Add a description for the secret, and choose when the secret will expire. Click **"Add"**.

![](Images/add%20a%20client%20secret.png)

6. Once the client secret is created, copy its Value; we will need it later.

![](Images/secret%20value.png)

7. Go back to **"App registrations"**, then repeat steps **2-5** to create another Azure AD application for the notification bot.

* **Name:** Name of your Teams App - if you are following the template for a default deployment, we recommend "Approvals Hub Agent".

* **Supported account types:** Select "Accounts in any organizational directory".

* Leave the "Redirect URI" field blank for now.

At this point you should have the following 4 values:

i. Application (client) ID for the Approvals Hub app.
ii. Client secret for the approvals app.
iii. Application (client) Id for the Approvals Hub agent.
iv. Client secret for the Approvals Hub agent.

We recommend that you copy the values, we will need them later.

## 2. Deploy to your Azure subscription

1. Click on the **Deploy to Azure** button below.
   
   [![Deploy to Azure](Images/deploybutton.png)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fluishdemetrio%2FMyApprovalsHub%2Fmaster%2FDeployment%2Fazuredeploy.json)

2. When prompted, log in to your Azure subscription.

3. Azure will create a "Custom deployment" based on the Approvals Hub ARM template and ask you to fill in the template parameters.

    > **Note:** Please ensure that you don't use underscore (_) or space in any of the field values otherwise the deployment may fail.

4. Select a subscription and a resource group.
   * We recommend creating a new resource group.
   
5. Enter a **Base Resource Name**, which the template uses to generate names for the other resources.
   * The `[Base Resource Name]` must be available. For example, if you select `approvalshub` as the base name, the name `approvalshub` must be available (not taken); otherwise, the deployment will fail with a Conflict error.
   * Please make sure to limit the base resource name with maximum of 18 characters.
   * Remember the base resource name that you selected. We will need it later.

6. Update the following fields in the template:

    i. **App Client ID**: The application (client) ID of the Microsoft Teams Approvals Hub tab application. (from Step 1)
    
    ii. **App Client Secret**: The client secret of the Microsoft Teams Approvals Hub tab app. (from Step 1)
    
    iii. **Agent Client ID**: The application (client) ID of the Microsoft Teams Agent bot app. (from Step 1)
    
    iv. **Agent Client Secret**: The client secret of the Microsoft Teams Agent bot app. (from Step 1)
    
    v. **Service Now Base URL**: The URL of the Service Now instance, e.g.,
    https://dev52638.service-now.com/.
    vi. **Service Now Username**: The username of the Service Now instance, e.g., admin.
    
    vii. **Service Now Password**: The password of the Service Now user.
    
    viii. **Service Now Client ID**:The client ID of the Service Now app, e.g.,
    0957207b89261110bc164aab6e288e80.
    
    ix. **Service Now Client Secret**: The client secret of the Service Now app.
    
    x. **Service Now Use Mock Service**: Inform True in case you want to mock the Service Now REST API data.
    
    xi. **Approvals Hub Bot Notification Url**: The URL for the Approvals Hub Agent bot.
    
7. **User App ExternalId [Optional]**: Default value is `fb65077d-ee8e-4755-a0fa-e646e0109484`. This **MUST** be the same `id` that is in the Teams app manifest for the user app.
    
        > **Note:** Make sure to keep the same values for an upgrade.

8. Agree to the Azure terms and conditions by clicking on the check box "I agree to the terms and conditions stated above" located at the bottom of the page.

9. Click on "Purchase" to start the deployment.

10. Wait for the deployment to finish. You can check the progress of the deployment from the "Notifications" pane of the Azure Portal. It may take **up to one hour** for the deployment to finish.

In case you get an error for the Microsoft.Web/sites/sourcecontrols step, it is probably due the build project timeout:

![](Images/deployment%20failed.png)

In this case, navigate to your resource group, on the side rail in the **Deployment** section, click on **Deployment Center** item. Click on the **"Logs"** tab to check the build result. In case it failed, click on **Sync** to rebuild.

![](Images/rebuild.png)

Once successfully build, proceed to the next steps.

## 3. Set-up Authentication

1. Navigate to the resource group with your deployment and open the Managed Identity:

![](Images/managed%20identity.png)

2. Copy the Client ID, we will need it later.

![](Images/managed%20identity%20clientid.png)

3. Open the App Service:

![](Images/open%20appservice.png)

4. On the side rail in the **Settings** section, navigate to the **Configuration** section. In the Application settings section, click on **"+ New application setting"**. Add the value **IDENTITY_ID** in the name, and paste the client ID for the managed identity that you copied in the step 2. Click "OK".

![](Images/managed%20identity%20appsettings.png)

5. Click on save.

![](Images/appservice%20save%20appsettings.png)

At the end, you must have the following settings:

![](Images/appsettings.png)

6. To validate your deployment, navigate to the **Overview** section and click on the App Service URL:

![](Images/appservice%20url.png)

Follows the expected result:

![](Images/expected%20result.png)