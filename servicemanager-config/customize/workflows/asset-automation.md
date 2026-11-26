# Asset automation

Asset automation provides a range of tasks for creating, retrieving and updating asset records, managing shared users, and creating projects. These automations can be used within a request workflow or as part of an Auto Task triggered from an asset record.

## Configuring asset automation

Add a Hornbill Automation node to your workflow and configure the following options:

| Option | Value |
| --- | --- |
| Application | Service Manager |
| Scope | Entity |
| Entity Name | Asset |
| Type | Select the type of automation you want to perform. |
| Task | Select the task you want to perform. |

The selected Type and Task determine which input and output parameters are available.

Select the **Help** button within the Hornbill Automation node for descriptions of the available input and output parameters.

### Identifying an asset

Tasks that operate on an existing asset require the Asset ID to identify the record.

* When configuring an Auto Task triggered from an asset record, set the Asset ID to **Auto** to use the current asset.
* When configuring a request workflow, use **Manual** to specify a known Asset ID or **Variable** to use an Asset ID obtained from an earlier node in the workflow.

## Built-in help

Each Hornbill Automation task provides built-in help to assist with its configuration. The help is specific to the selected task and provides information about the available input and output parameters.

To access the help:

1. Open the properties of a Hornbill Automation node in the workflow designer.
2. Select the Application, Scope, Entity Name, Type and Task.
3. Click the **Help** button in the Process section.

The built-in help provides information about:

* **Input parameters.** The information supplied to the automation when it is executed.
* **Output parameters.** The information returned by the automation that can be used in subsequent workflow nodes.

When configuring an automation, refer to the built-in help to understand the purpose of each parameter and the information it expects or returns.

The following sections describe the available automation tasks, their intended use and any additional configuration considerations.

---

## Create Asset

Use the Create Asset automations to create new asset records as part of a workflow. This can help ensure that assets are registered consistently during procurement, provisioning and onboarding processes without requiring an analyst to manually create each record.

### Create Asset available tasks

| Task | Description |
| --- | --- |
| Create Generic Asset | Create an asset using general asset properties. |
| Create Computer Asset | Create a desktop, laptop, server or other computer asset. |
| Create Computer Peripheral Asset | Create a peripheral asset, such as a monitor or docking station. |
| Create Mobile Device Asset | Create a mobile device asset, such as a smartphone or tablet. |
| Create Network Circuit Asset | Create a record representing a network or communications circuit. |
| Create Network Device Asset | Create a network device asset, such as a router or switch. |
| Create Printer Asset | Create a printer asset. |
| Create Software Asset | Create a software asset record. |
| Create Telecoms Asset | Create an asset associated with telecommunications equipment. |

### Create Asset configuration considerations

Select the task that corresponds to the class of asset you want to create. The available properties depend on the selected task.

Asset information can be populated using fixed values, information collected through Intelligent Capture, or output parameters from earlier workflow nodes.

Where an Asset ID is returned, it can be used in subsequent automation nodes to perform additional actions on the newly created asset.

### Create Asset example

An employee onboarding workflow can use the Create Computer Asset task to register a new laptop using information provided during the provisioning process. Subsequent workflow nodes can use the returned Asset ID to update the asset or associate it with the employee.

---

## Create Project

Use the Create Project automation to initiate project-based work in relation to an asset.

This automation is useful when work associated with an asset extends beyond routine asset management and needs to be managed as a project.

### Create Project typical uses

* Initiating an infrastructure upgrade project.
* Managing the replacement of business-critical equipment.
* Coordinating the implementation of a new system.
* Managing the decommissioning of a complex asset.

### Create Project example

An Auto Task available from a server asset record could initiate a project to manage the migration or replacement of that server.

---

## Get Asset Information

Use the Get Asset Information automations to retrieve information from an existing asset record. The information returned can be used in subsequent workflow nodes, including decision nodes, emails, activities and other automations.

### Get Asset Information available tasks

| Task | Description |
| --- | --- |
| Basic Asset | Retrieve properties common to asset records. |
| Get Asset Custom Properties | Retrieve custom properties associated with an asset. |
| Get Computer Peripheral Asset Details | Retrieve computer peripheral properties. |
| Get Computer System Asset Details | Retrieve computer system properties. |
| Data Processing Record Asset | Retrieve data processing record properties. |
| Mobile Device Asset | Retrieve mobile device properties. |
| Network Circuit Asset | Retrieve network circuit properties. |
| Network Device Asset | Retrieve network device properties. |
| Printer Asset | Retrieve printer properties. |
| Software Asset | Retrieve software properties. |
| System Asset | Retrieve system asset properties. |
| Telecoms Asset | Retrieve telecommunications asset properties. |

### Get Asset Information configuration considerations

Select the task based on the information required by your workflow. You do not need to retrieve class-specific information if the properties common to all assets provide the information you need.

Use the output parameters from the selected task to make the retrieved information available to subsequent workflow nodes.

### Get Asset Information example

An asset replacement workflow can retrieve information about an existing computer and use a Decision node to determine whether the asset should be repaired or replaced based on its age or warranty information.

---

## Shared Users

Use the Shared Users automations to manage the users with whom an asset is shared.

These tasks are particularly useful for managing assets that are used by multiple employees, such as shared workstations, pool laptops and departmental equipment.

### Shared Users available tasks

| Task | Description |
| --- | --- |
| Get Shared Users | Retrieve the users with whom an asset is currently shared. |
| Add Shared User | Add a user to the asset's shared users. |
| Remove Shared User | Remove a user from the asset's shared users. |

### Shared Users configuration considerations

All three tasks require the Asset ID. When adding or removing a shared user, also specify the User ID of the user concerned.

Sharing an asset with a user should not be confused with changing the ownership of the asset.

### Shared Users example

A workflow for requesting access to shared equipment can add an employee as a shared user following approval. A corresponding equipment return or employee offboarding workflow can remove the employee from the asset's shared users.

---

## Update Asset

Use the Update Asset automations to modify information held against an existing asset record.

Automating asset updates helps maintain accurate asset records as assets progress through their lifecycle.

### Selecting a task

Select the update task that corresponds to the properties you want to modify. Where class-specific properties need to be updated, select the appropriate task for the class of asset.

### Update Asset typical uses

* Updating an asset's operational status.
* Recording changes to an asset's location.
* Updating ownership or assignment information.
* Recording procurement and warranty information.
* Updating technical specifications.
* Recording changes to custom asset properties.
* Updating asset information during retirement or disposal.

### Update Asset configuration considerations

Ensure that the Asset ID identifies the asset you intend to update.

Use values from Intelligent Capture or earlier workflow nodes to populate the properties being updated.

Review the input parameters carefully to ensure that only the intended properties are updated. Refer to the Help button for information about the individual parameters.

### Update Asset example

An employee offboarding workflow can update a returned laptop to reflect its new location and availability. Once any required inspections or maintenance have been completed, a further automation can update the asset to reflect that it is ready to be reissued.

---

## Using asset automations together

Multiple asset automations can be combined within a single workflow to support an asset management process.

For example, an asset provisioning workflow could:

1. Collect asset information using Intelligent Capture.
2. Create the asset using the appropriate Create Asset task.
3. Use the returned Asset ID in subsequent automation nodes.
4. Update the asset with additional information following provisioning.
5. Add shared users where required.

When designing a workflow, consider using Decision nodes to evaluate the outcome of an automation before progressing to subsequent steps.
