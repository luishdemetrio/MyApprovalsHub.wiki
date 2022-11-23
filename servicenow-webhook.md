- Webhook for the Incidents of Service Now
    - [Prerequisites](#prerequisites) 
    - [Steps](#Deployment-Steps)
        - [Register Azure AD application](#1-register-azure-ad-application)
        - [Deploy to Azure subscription](#2-deploy-to-your-azure-subscription)
        - [Set-up Authentication](#3-set-up-authentication)
        - [Add Permissions to your app](#4-add-permissions-to-your-app)
        - [Create the Teams app packages](#5-create-the-teams-app-packages)
        - [Install the apps in Microsoft Teams](#6-install-the-apps-in-microsoft-teams)
- - -

# Prerequisites

To begin, you will need: 

* Have the Approvals Hub working  
* Service Now Environment

- - -

# Configuration Steps

Business Rules are server-side logic that execute when database records are queried, updated, inserted, or deleted. For more details, please check the [Service Now Business Rules](https://developer.servicenow.com/dev.do#!/learn/learning-plans/tokyo/servicenow_application_developer/app_store_learnv2_scripting_tokyo_business_rules) documentation.

1. Navigate to **System Definitions** > **Business Rules**.

![](Images/snow-br-menu.png)

2. Click on **New**:

![](Images/snow-br-new.png)

3. Set up the business rule:
* Provide your new Business Rule a descriptive name, I am using **Teams Incident Notification**
* Specifies the database table containing the records this logic will run against, in this case it is the **Incident** table.
* Check the **Advanced** option.
* Define that the business rule should run **after** the insert.
* Add a filter condition to consider only **active** registers (this is to avoid duplicity).

![](Images/snow-br-whentorun.png)

4. Navigate to the **Advanced** tab. In the **Script editor**, **add** the following code:

```javascript
(function executeRule(current, previous) {
    
    var desc = current.description.toString().replace(/(?:\r\n|\r|\n)/g, ' ');
    var short_description = current.short_description.toString().replace(/(?:\r\n|\r|\n)/g, ' ');
    
    //replace the URL with your Service Now instance address
    var link_appl = encodeURI("https://dev52648.service-now.com/incident.do?sys_id=" + current.sys_id);
  
	// get the user's email address
    var usr = new GlideRecord('sys_user');
    usr.get('sys_id', current.getValue("caller_id"));
    var reported_by_email = usr.getValue('email');
	
	//json with the Incident info
    var body = {
        "Title": short_description,
        "CaseId": current.number.toString(),
        "ShortDescription": short_description,
		"LongDescription": desc ,
		"ViewDetailsUrl": link_appl,
		"Requestor": reported_by_email,
		"OpenedAt": current.getValue("opened_at"),
		"Impact" : current.getValue("impact"),
        "Urgency" : current.getValue("urgency"),
        "Priority": current.getValue("priority"),
        "State" : current.getValue("state")
    };
	
    try {
        var r = new sn_ws.RESTMessageV2();
        //change the URL with the address of your Approval Hub Agent
		r.setEndpoint("https://opapp01agent.azurewebsites.net/api/snownewincident");
		r.setHttpMethod("POST");
        r.setRequestBody(JSON.stringify(body));
	
		r.setRequestHeader("Accept","application/json");
		r.setRequestHeader('Content-Type','application/json');
      
        var response = r.execute();
        var httpStatus = response.getStatusCode();
		
    } catch (ex) {
        var message = ex.message;
		gs.error("Error message: " + message);
    }

    gs.info("Webhook target HTTP status response: " + httpStatus);
  
    
})(current, previous);
```

5. Click on **Submit**:

![](Images/snow-br-script.png)

For more details, please read the post [Creating Webhooks in ServiceNow](https://www.transposit.com/devops-blog/itsm/creating-webhooks-in-servicenow/).