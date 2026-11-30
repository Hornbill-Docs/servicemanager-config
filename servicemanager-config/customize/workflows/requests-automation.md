---
layout: article-toc
---
# Requests Automation

The Service Manager workflows are used to automate the processing of the requests that have been raised. This page contains information on the request automation that can be used in the workflow designer to build unique and powerful workflows for your requests.

---

## Access Control

Use the Access Control automation to lock or unlock the details section or the Actions on a request. Only users with an appropriate role or application right will be able to use a locked action or have the ability to unlock the action for others to use.

![Workflow Lock Automation](/_books/servicemanager-config/images/workflow-lock-automation.png)

### Using access control

* On an incident, the resolution action could be locked until other actions have been completed.
* On a change, the details might be locked once a change has been approved.
* Only allow full access users the ability to apply certain actions.

![Workflow Lock Action](/_books/servicemanager-config/images/workflow-lock-action.png)

### Available Tasks

#### Lock / Unlock Request Actions

Lock or unlock individual actions on a request. The option *Default Lock Type* can apply or remove the locks from all actions.

#### Lock Request Details

Lock the main details section of the request. This includes both the summary and description.

#### Unlock Request Details

Unlock the main details section of the request. This includes both the summary and description.

### Overriding a locked action

Users that have a [Full Access](/servicemanager-config/setup/service-manager-roles#system-roles) role can override a locked action for the request type that they have full access to. They can themselves use the locked action, or they can click on the padlock icon to unlock the action for other users.

![Locked Resolution Action](/_books/servicemanager-config/images/request-locked-resolution.png)

:::tip
An **Update Locked** application right is available for each request type. [Custom roles](/esp-config/organizational-data/roles#user-created-roles) can be created with these rights to provide access to select users without having to give them full access to a request type.
:::

---

## Assessment

Use the Assessment automation to initiate an Assessment Questionnaire on a request.

![Assessment Automation](/_books/servicemanager-config/images/workflow-assessment.png)

This Hornbill Automation will present an [Assessment Questionnaire](/servicemanager-config/administration/assessment-questionnaires) on the [Assessment Action](/servicemanager-user-guide/service-portfolio/requests/assessment-action) of a request. Based on the user's responses to the questionnaire, an assessment level is automatically calculated and applied to the request.

![Start Assessment Questionnaire](/_books/servicemanager-config/images/impact-assessment-button.png)

### Available tasks

* **Impact**. The magnitude of the effect that an incident, problem, or change has on business processes.
* **Priority**. An indicator of the order that issues should be addressed.
* **Risk**. The possibility that an event will occur and negatively affect the achievement of service objectives.
* **Urgency**. How quickly a service issue needs to be addressed to prevent significant business impact or disruption.

### Options

#### Mandatory Options

* **Request ID**. In almost all cases this should be set to Auto. The Request ID is a predefined input parameter that contains the Request ID of the request that the workflow is associated with.
* **Questionnaire**. This option will need to be set to **Manual** and then one of the available assessment questionnaires needs to be selected. If the drop-down list is empty, this suggests that the assessment selected in the task field (Impact, Priority, Risk, or Urgency) doesn't have any [questionnaires](/servicemanager-config/administration/assessment-questionnaires) defined, or none with an active status.

### Example Workflow

![Example Workflow](/_books/servicemanager-config/images/example-assessment-workflow.png)

---

## Assets

Use these Hornbill Automations for managing assets that are associated to the request:

* Add All Owned by Customer
* Add Generic Assets Owned by Customer
* Add Computer System Assets Owned by Customer
* Add Computer Peripheral Assets Owned by Customer
* Add Mobile Device Assets Owned by Customer
* Add Network Device Assets Owned by Customer
* Add Printer Assets Owned by Customer
* Add Software Assets Owned by Customer
* Add Telecoms Assets Owned by Customer
* Create Generic Asset
* Create Computer System Asset
* Create Computer Peripheral Asset
* Create Mobile Device Asset
* Create Network Device Asset
* Create Printer Asset
* Get All Assets
* Get All Generic Assets
* Get All Computer Peripheral Assets
* Get All Mobile Device Assets
* Get All Network Device Assets
* Get All Printer Assets
* Get All Software Assets
* Get All Telecoms Assets
* Update All Assets - General Information
* Update Computer Assets - Additional Properties
* Update Computer Assets - General Information
* Update Computer Peripheral Assets - Additional Properties
* Update Computer Peripheral Assets - General Information
* Update Mobile Device Assets - Additional Properties
* Update Mobile Device Assets - General Information
* Update Network Device Assets - Additional Properties
* Update Network Device Assets - General Information
* Update Printer Assets - Additional Properties
* Update Printer Assets - General Information
* Update Software Assets - Additional Properties
* Update Software Assets - General Information
* Update Telecoms Assets - General Information

---

## Assignment

Use the Assignment node to automatically assign a request to different Service Manager users or teams.

* **Assign to Service Team**: Use this option to assign the request to the team that supports the service. If no team supports the service that the request is logged against, then the request is not assigned. If more than one team supports the service, the request is assigned to the team that has supported the service the longest. This automated task does not assign the request to an individual within the team(s) supported by the service.
* **Assign to Team**: Use this option to assign the request to a specified team.
* **Assign to Owner**: Use this option to assign the request to a specific Service Manager agent.
* **Assign to Owner (Variable)**: Use this option to assign the request to a specific Service Manager analyst using a dynamic value provided by a runtime variable that has been populated using Intelligent Capture or through the Get Information nodes.
* **Unassign Owner**: Use this option to remove the current owner from the request without affecting the team to which the request is assigned.
* **Assign to Request Creator**: Use this option to automatically assign the request to the Service Manager agent who raised the request.
* **Assign to Most Available Analyst**: This automation works on the basis of capacity. The system will look through the members of the selected team and will assign the request to the member who has the least amount of open requests. If multiple team members have an equal number of open requests and have the least amount of assigned requests, the system will allocate the request to the team member who has had the greatest amount of time pass since their last assignment.
* **Assign on Round Robin Basis**: Round robin assignment is a great way to automatically assign requests to the members of a team. The system will look through the members of the selected team and will assign the request to the member who has had the greatest amount of time pass since their last assignment. The system will take into account the user's status, which is found on their profile. If the user's status is set to anything other than *Available*, that user will not be considered for assignment. This does not take into account the volume of requests assigned to each user.

---

## Authorization Decision

Use the Authorization Decision node to mark a request with the current status of an authorization. This works independently of any particular type of authorization. Setting the authorization decision will typically follow the outcome of an [authorization](/esp-config/automation/authorization); however, it can also be used in any circumstance where some form of acceptance is required.

![Authorization Decision Automation](/_books/servicemanager-config/images/workflow-authorization-decision.png)

### Available Authorization Decision tasks

* Approved
* Clear
* Pending
* Rejected

### Using the Authorization Decision

Each time the Authorization Decision is used in the workflow, the request is updated with this decision.  This can be seen within the request's information panel.

![Authorization Decision on a request](/_books/servicemanager-config/images/request-authorization-decision.png)

The Advanced Filter and [Views](/servicemanager-user-guide/request-list/views) on the request list can also be used to display requests based on their different authorization states.

### Workflow Example

This is an example of how the Authorization Decision could be used when designing a workflow.

* Before an authorization, the Authorization Decision can be set to **Pending**.
* Once an authorization has taken place, a decision node can be used to branch the workflow based on the outcome of the authorization.
* If rejected, the authorization decision is set to **Rejected**.
* If approved, the authorization decision is set to **Approved**.
* If no match, which might be the result of the authorization expiring, the original **Pending** can be cleared before continuing with the workflow.

![Authorization Decision Example](/_books/servicemanager-config/images/workflow-authorization-decision-example.png)

---

## Collaboration

Use the Collaboration node to post an automated update onto a public workspace at any stage in a workflow. This will be visible to members of the specified workspace — on the timeline of the workspace and in members' News Feeds.

* Comment on Existing Public Workspace Post
* Comment on Request Source Post
* Post to Public Workspace

---

## Email Notifications

Use the Email Notification nodes to send email templates to different Request stakeholders. Configuration options include recipient, which email template to use, and which mailbox to send the email from.

* Email Contact
* Email Co-worker
* Email Customer
* Email Customer Manager
* Email External Address
* Email Request Owner

---

## Get Request Information

Use the Get Request Information node to retrieve request data at any stage in your workflow. This node extracts key request variables—such as Customer, Status, Site, and Priority along with responses to custom Intelligent Capture questions and organization attributes, making this information available for downstream workflow decisions or other nodes.

* **Category Details**: This is designed to get information about both the request category and the resolution category. Use this for making decisions based on the selected category.
* **Customer Details**: Get more information about the customer to help drive the workflow. Find out who their manager is. Check the custom fields for things like VIP status.
* **Source Email Details**: If the request was raised from an email, you can use this to get details such as the email of the sender. This is particularly useful when the contact or user does not exist in your system.
* **Organization Details**: Use when supporting external organizations. This can be particularly useful to check for information stored in the custom fields of the organization. Find out the location of the organization to determine which service desk or team to assign the request to.
* **Owner Details**: Use this if you need more detail about the request owner than what the Request Details provide. A commonly used output is the owner's manager.
* **Raised By Details**: Gather information about who raised the request. This can be particularly useful on request types that don't include customers. For example, you may want to include some automation on a change workflow that communicates back to the person who raised the change.
* **Request Details**: This returns all the key information about a request. This is one of the most-used automations in a request workflow.
* **Intelligent Capture Answers**: This lets you interrogate the answers that were provided during the capture phase of a request. Make decisions based on the provided answers to drive your workflow. Use the outputs to share the answered questions in an email notification.
* **Service Details**: Get the details of the associated service. When a request is first raised, you may want to check the status of the service and send an automated email to the customer about the service not being available.
* **Site Details**: Your workflow may have location-specific responses to an issue. Use the Manager IDs to help communicate issues at a site. You could add the managers as a connection or send them a notification of high-priority incidents.
* **Team Details**: Get information about the team that the request is currently assigned to. Two useful outputs are the IDs of the team's manager and leader, allowing you to send notifications, escalate, or add as a member.

---

## HAi

The HAi automation brings the power of AI to a request's workflow lifecycle.

![HAi Automation Node Type](/_books/servicemanager-config/customize/workflows/images/hai-automation.png)

### HAi tasks

* **askHAi**: This automation task uses askHAi to generate a output from a message.
* **askHAi Request Details**: This automation task uses askHAi with additional context from the request to generate a output from a message. The following information within a request is analyzed:
  * Summary and description.
  * Customer facing request timeline updates.
  * Intelligent Capture questions and answers.
  * Customer Feedback questions and answers.
  * Live Chat transcripts.
* **Get Sentiment**: This automation task uses HAi to analyze a request's sentiment. When an AI finishes a sentiment analysis, it classifies the emotional tone of the text and sets the sentiment as positive, negative, or neutral.
* **Summarize Request**: This automation task uses HAi to generate a [request summary](/servicemanager-user-guide/hai/request-summarizer).

### HAi mandatory options

* **Request Id**: The request ID of the problem record to suspend. This is a mandatory field. It is recommended that this be set to **Auto** which will automatically use the request ID of the problem record that is being processed in the workflow. If you select **Manual**, you will need to provide a valid request ID.
* **Prompt**: Required for the askHAi automation tasks.

### HAi output

* **Response**: The response provided by HAi which can be used for further automation.  The response is stored in the `&[global["flowcoderefs"]["askHAiRequestDetails"]["response"]]` variable.

---

## Integration

Use the Integration node at any stage of a workflow, where you wish to invoke specific actions against a third-party application from the available list of applications.

* Create Jira Request
* Add Jira Request Comment
* Log New Service Request

---

## Linked Requests

Use the Linked Requests node to automatically add, update, and resolve linked requests. Linked requests are those that have been linked using the [Link Request Action](/servicemanager-user-guide/service-portfolio/requests/link-action) on a request form.

![Linked Requests Automation](/_books/servicemanager-config/images/workflow-linked-requests.png)

* **Add Linked Request**. This task is designed to link a single request to the request that is running the workflow.  The Request ID of the request to be linked must be available to the workflow. This automates the manual feature provided on the [Link Request Action](/servicemanager-user-guide/service-portfolio/requests/link-action).
* **Resolve Linked Requests**. This will update the status of the linked requests to *resolved*. This may exclude any request that has outstanding activities. This automates the manual *Resolve Linked Requests* option that is available on the [Resolve and Close](/servicemanager-user-guide/service-portfolio/requests/resolve-and-close-action) request action.
* **Update Linked Requests**. This task will add a Timeline update to the linked requests. The update is a string of text that is provided in the `Content` option.

---

## Log Request

Use the **Log Request** node type to automatically log another request at a particular point in the workflow. This can be used when an additional request is required to fulfill the original request.  For example, an incident might result in the raising of a problem or change request. Another example might be a service request for initiating a new starter.  Additional requests can be raised for different teams or areas within the business to fulfill.

![Log Request Automation](/_books/servicemanager-config/customize/workflows/images/log-request-automation.png)

### Before adding a Log Request automation

* Make sure that the request type being logged is enabled in the service that the request is being logged under.
* Make sure that service subscriptions are in place for new requests that require a customer.
* Be familiar with the workflow that will be used in the new request and the data that is required to fulfill the workflow.
* Be aware of loops.  Avoid situations in the workflow where the logging of one request leads to the logging of another, and potentially ending up in a loop.

### How to add a Log Request automation

1. Add a Hornbill Automation node to the workflow.
1. Open the node’s settings by clicking on the cog icon.
1. Under the Scope field select Entity.
1. Under the Entity field select Requests.
1. Under the Type field select Log Request.
1. Under the Task field select the type of request to be logged.

### Available Log Request tasks

* Log New Change
* Log New Incident
* Log New Known Error
* Log New Problem
* Log New Release
* Log New Request

### Log Request Options

The **Options** allow you to pre-populate the new request with information. The options that start with "Copy" will take the values directly from the request that it is being logged from.

#### Request ID

This automation is one of the few where the Request ID is not mandatory. This provides some flexibility with how the new request might be linked with another request.

* **Auto**. When set to auto, the new request will be automatically linked with the request it is being raised from.
* **Manual**. A request ID can be manually entered for which the new request will be linked with.
* **Variable**. A request ID that is stored in a variable can be used for which the new request will be linked with.
* **Ignore**. When set to ignore, the new request will not be automatically linked with any request.

:::important
Make sure that the new request being logged has all the information required to fulfill the workflow it is using.
:::

### Output

The output of this Hornbill Automation is the ID of the new request.  This can be used within the same workflow to make additional updates to the new request after it has been logged.

---

## Questions

* Delete Questions

---

## Request Service

The Request Service automation is used to manage the service that the request is raised against. Additional services that underpin or depend on this service can also be added to the request. This is equivalent to the [Linked Services Action](/servicemanager-user-guide/service-portfolio/requests/linked-services-action) on a request where services can be manually linked.

![Request Service Automation](/_books/servicemanager-config/images/workflow-request-service.png)

### Before you begin

* Read about the [services automation](/servicemanager-config/customize/workflows/services-automation).
* This automation can only be used when a request is associated to a Technical Service.
* Only Business Services will be added when used.

### Add related services

A business service can be underpinned by technical services, or an issue with a technical service may impact the services that depend on it.  This task looks at the service under which the request was raised and then links all of the [related services](/servicemanager-user-guide/service-portfolio/services/overview#services) based on a selected type of relationship between the services listed below.

* The Related Service and Request Service depend on each other.
* The Request Service depends on the Related Service.
* The Related Service depends on the Request Service.

### Add linked service

This task allows for a single service to be added to the list of associated services to the request.  Rather than associating all services based on relationship type, this allows for a single service to be linked.

* *Linked Service Option*. This is a mandatory option that requires the ID of the service that needs to be linked. When set to Manual, a list of services is provided. When set to Variable, the variable needs to match the [ID of the service](/servicemanager-external-db/tables/h-itsm-services).

### Update service status

This task allows for the [status](/servicemanager-user-guide/service-portfolio/services/service-availability) to be updated on the service that the request has been raised against. The service status can help both the support staff and users on the portals to identify when a service is impacted or unavailable. The changes in service status can also contribute to the [service availability metrics](/servicemanager-user-guide/service-portfolio/services/service-availability#availability-metrics).

---

## Suspend

The **Suspend** automation pauses the progress of a workflow until a user performs a specific manual action on a request. Use this when a process requires human input before it can continue to the next step.

Common reasons to use **Suspend** include waiting for a user to:

* Set a priority.
* Add a customer.
* Assign ownership.
* Define a resolution.

![Suspend Automation configuration](/_books/servicemanager-config/images/workflow-suspend.png)

### Configure a Suspend automation

The following options are available when configuring a Suspend automation:

#### Action Focus

This option lets you choose which request action has focus when viewing the request while the workflow is suspended. This helps to guide users to the area of the request that requires their attention to resume the workflow.

#### Expiry Period

This option allows you to set a time period for the workflow to be suspended. If the workflow is still suspended after this time period, the workflow will automatically resume. This is particularly useful for situations where a request might be waiting for a customer response.  If the customer doesn't respond within the expected time frame, the workflow can automatically continue.

#### Notices

Notices are displayed at the top of the request form while a workflow is suspended. This is a great way to provide instructions to users on what they need to do to resume the workflow.  For example, if the workflow is waiting for a priority to be set, the notice could say "Please set the priority of this request to resume processing".  Notices can be added for both internal and external users. Notices are automatically removed once the workflow is resumed.

* **Add Notice**: Select **Yes** to add a notice when the workflow is suspended.
* **Notice Type**: You can choose between an alert or an information notice. An alert notice is highlighted in red to indicate that attention is required, while an information notice is highlighted in blue to indicate that the user needs to be aware of something.
* **Notice Text**: This is the message that will be displayed to users while the workflow is suspended.
* **Notice Visibility**: This allows you to choose whether the notice is displayed to internal users, external users, or both.

### Available suspend tasks

* Await Expiry
* Wait for List of Request Authorizers
* Wait for Attachment
* Wait for Request Closure
* Wait for Request Closure Category
* Wait for Request Connection
* Wait for Custom Field
    :::note
    Not all custom fields are accessible for selection. Specifically, fields categorized as 'longtext' are not included in the selectable list of custom fields. For instance, custom fields numbered 31 through 40 fall into this category and are thus unavailable for use.
    :::
* Wait for Customer
* Wait for Feedback
* Wait for Request Description
* Wait for Document
* Wait for Request Email
* Wait for External Reference
* Wait for Impact Assessment
* Wait for Linked Assets
* Wait for Linked Request
* Wait for Linked Requests Completion
* Wait for Linked Request Update
* Wait for Linked Services
* Wait for New Request Owner
* Wait for Request Off Hold
* Wait for Request Owner
* Wait for Request Priority
* Wait for Request Category
* Wait for Request Resolution
* Wait for Request Site
* Wait for Status Change
* **Wait for Status or Substatus Change**: The workflow will resume when there is a change to either the status or substatus of the request.
* Wait for Request Summary
* Wait for Request Team
* Wait for Request Update
* Wait for Urgency Assessment

---

## Update Request

The Update Request automations provide a range of tasks for updating information held against an existing request. These tasks can be used to automate changes to request details, categorization, prioritization, status, service information and the request Timeline.

Using these automations helps maintain consistent request information throughout the lifecycle of a request and reduces the need for manual updates by analysts.

### Configuring request updates

Add a Hornbill Automation node to your workflow and configure the following options:

| Option | Value |
| --- | --- |
| Application | Service Manager |
| Scope | Entity |
| Entity Name | Requests |
| Type | Update Request |
| Task | Select the update task you want to perform. |

In most cases, the Request ID should be set to **Auto** to use the request associated with the running workflow.

> **Tip:** To update a different request, use **Manual** to specify a known Request ID or **Variable** to use a Request ID obtained from an earlier workflow node.

Select the **Help** button within the Hornbill Automation node to view descriptions of the input and output parameters for the selected task.

### Request update tasks

The available tasks are grouped below according to the information they update.

#### Categorization

| Task | Description |
| --- | --- |
| Remove Request Category | Remove the existing request category. This task is deprecated. |
| Remove Closure Category | Remove the existing closure category. |
| Request Category | Set or change the category associated with a request. |
| Closure Category | Set or change the category used to classify the outcome of a request. |

Categorization can be automated to ensure that requests are classified consistently based on information collected during Intelligent Capture or decisions made within a workflow.

For more information, see [Category action](/servicemanager-user-guide/service-portfolio/requests/category-action).

#### Request details

| Task | Description |
| --- | --- |
| Custom Fields | Update values held in the request's custom fields. |
| Details | Update general request information, such as the summary and description. |
| External Reference | Update the reference to a record held in an external system. |
| Source | Update the recorded source of the request. |

These tasks can be used to supplement or modify information collected during request logging, record information obtained from integrations, or store information generated during the workflow.

For more information, see [Request details](/servicemanager-user-guide/service-portfolio/requests/request-details).

#### Customer and location

| Task | Description |
| --- | --- |
| Customer | Change the customer associated with the request. |
| Site | Set or change the site associated with the request. |
| Site (Customer's Site) | Update the request's site using the site associated with the customer. |

These tasks can be used to ensure that the correct customer and location information is associated with a request, particularly when requests are raised on behalf of another user or generated through an automated process.

#### Prioritization and assessment

| Task | Description |
| --- | --- |
| Impact | Update the impact associated with the request. |
| Priority | Set or change the priority of the request. |
| Priority Matrix | Apply a priority matrix to determine the priority of the request. |
| Risk | Update the risk associated with the request. |
| Urgency | Update the urgency associated with the request. |

These tasks can be used to apply consistent prioritization based on information collected during request logging, assessments or decisions made within the workflow.

When using a priority matrix, consider whether the required assessment information has been established before applying the matrix.

For more information, see [Priority Matrices](/servicemanager-config/administration/assessment-priority-matrices).

#### Status and resolution

| Task | Description |
| --- | --- |
| First Time Fix | Update whether the request has been recorded as a first time fix. |
| Place On Hold | Place the request into an on-hold state. |
| Resolution Text | Update the text describing the resolution of the request. |
| Status | Update the status of the request. |

These tasks can be used to manage the progression of a request through its lifecycle, including recording resolution information and managing periods when work on a request cannot continue.

Placing a request on hold can affect service level timers. Consider the service's on-hold configuration when using this automation.

Updating the Resolution Text and updating the Status are separate operations. Where both are required, include the appropriate tasks in the workflow.

For more information, see [Request Overview](/servicemanager-user-guide/service-portfolio/requests/overview) and [Request Sub-statuses](/servicemanager-config/administration/request-sub-statuses).

#### Service and service level

| Task | Description |
| --- | --- |
| Service | Update the service associated with the request. |
| Service Level | Update the service level associated with the request. |

These tasks can be used to ensure that a request is associated with the appropriate service and service level as more information becomes available during the workflow.

When changing a service or service level, consider the impact on service level management and the configuration associated with the selected service.

#### Timeline updates

| Task | Description |
| --- | --- |
| Timeline | Add an update to the request Timeline. |

Use the Timeline task to record information about the progress of a workflow, the outcome of an automated action, or other information relevant to the request.

Timeline updates can include fixed text and variables obtained from earlier workflow nodes.

When configuring a Timeline update, consider the intended audience and select the appropriate visibility to control whether the information is available to the customer or restricted to the team working on the request.

For more information, see [Overview of request actions](/servicemanager-user-guide/service-portfolio/requests/request-actions).

### Common request update options

Depending on the selected task, options may be available to control how an update is recorded in the request Timeline.

* **System Timeline Update.** Controls whether a system-generated Timeline entry is added to record the update.
* **Manual Timeline Update.** Allows you to provide your own text describing the update.
* **Visibility.** Controls who can view the associated Timeline update.
