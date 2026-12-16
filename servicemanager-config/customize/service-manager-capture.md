---
layout: article-toc
keywords: progressive capture,app.itsm.progressiveCapture.new
---

# Using Intelligent Capture

Intelligent Capture allows you to control what information is collected when a request is manually raised in Hornbill Service Manager.

An Intelligent Capture script can present users with a series of questions and forms to gather information needed to identify, categorize and fulfill a request.

The information collected can be used to populate request details, determine the appropriate request type, and support subsequent workflow activities.

Intelligent Capture scripts can be initiated from several locations within Service Manager, including the Request List, Email View, and Employee and Customer Portals.

![Capture Question](/_books/servicemanager-config/customize/images/portal-custom-capture-question.png)

## Before You Begin

Before configuring or managing Intelligent Capture scripts, ensure that you have:

- **Appropriate permissions:** You must have either the Admin Role or the Progressive Capture Manager Role to access the [Intelligent Capture Designer](/esp-config/automation/intelligent-capture-designer).
- **Designer knowledge:** Familiarity with creating and managing capture scripts in the Intelligent Capture Designer.
- **Configuration knowledge:** An understanding of how to locate and manage the Service Manager application settings settings using [Configuration](/servicemanager-config/advanced-tools-and-settings/application-settings).

## Where Intelligent Capture Is Used

Intelligent Capture scripts can be initiated from different locations, depending on how a request is being raised.

| Location | How Intelligent Capture is initiated |
| --- | --- |
| Request List | Users select Raise New or choose an individual request type. |
| Email View | Users select Raise Request from the More menu when viewing an email. |
| Employee Portal | Users select a request model associated with a service. |
| Customer Portal | Contacts select a request model associated with a service. |

## Raising Requests from the Request List

When raising a request from the [Request List](/servicemanager-user-guide/request-list/overview/), users can follow an Intelligent Capture script to provide the information required to submit the request.

The Raise New button, located at the top-right of the Request List, provides two ways to initiate Intelligent Capture.

![Raise New Request](/_books/servicemanager-config/customize/images/raise-new-request-button.png)

### Generic Raise New

Selecting the main **Raise New** button starts a generic Intelligent Capture script that is not associated with a specific request type.

This is particularly useful for service desk staff who may receive a telephone call or other enquiry without initially knowing what type of request needs to be raised.

The capture script can guide the user through a series of questions to establish the nature of the request and determine the appropriate request type.

The script used by this option is specified using the following system setting:

| Setting | Description |
| --- | --- |
| `app.itsm.progressiveCapture.newRequest` | Defines the Intelligent Capture script used by the generic Raise New option. |

### Selecting a Specific Request Type

The down-arrow alongside Raise New displays the available request types that the user has permission to raise.

Selecting one of these options starts the Intelligent Capture script associated with that particular request type.

The following settings determine which capture script is used for each request type.

| Request Type | Configuration Setting |
| --- | --- |
| Incident | `app.itsm.progressiveCapture.newIncident` |
| Service Request | `app.itsm.progressiveCapture.newServiceRequest` |
| Problem | `app.itsm.progressiveCapture.newProblem` |
| Known Error | `app.itsm.progressiveCapture.newKnownError` |
| Change | `app.itsm.progressiveCapture.newChange` |
| Release | `app.itsm.progressiveCapture.newRelease` |

This approach allows you to maintain a separate Intelligent Capture script for each request type, ensuring that users are presented with questions relevant to the type of request they are raising.

### Controlling the Raise New Options

The Raise New button can be configured to show either the generic option or the individual request types. This can help reduce the number of Intelligent Capture scripts that need to be maintained.

Two system settings control the available options:

| Setting | Behavior |
| --- | --- |
| `app.request.raiseNew.hide` | When set to **ON**, hides the generic Raise New option. Users must select a specific request type from the available options. |
| `app.request.raiseNew.limit` | When set to **ON**, only displays the generic Raise New option and removes the ability to select an individual request type. |

These settings provide two different approaches to managing Intelligent Capture:

**Hide the Raise New option.**
Use this when you want users to select a specific request type before starting Intelligent Capture. This allows you to maintain separate capture scripts for each request type without needing to maintain a generic script.

**Limit users to the generic Raise New option.**
Use this when you want all requests to start through a single Intelligent Capture script.

The request type can then be determined during the capture process, for example by using the [Request Type form](/servicemanager-config/customize/service-manager-capture-forms#release-type) or by selecting a Request Catalog Item on the [Services form](/servicemanager-config/customize/service-manager-capture-forms#services).

## Raising Requests from Email

Users can also raise a new request directly from an email in the Email View.

When viewing an email, selecting **Raise Request** from the More menu initiates an Intelligent Capture script.

![Raise Request](/_books/servicemanager-config/customize/images/raise-request-from-email.png)

By default, the capture script specified in the following setting is used:

| Setting | Description |
| --- | --- |
| `app.itsm.progressiveCapture.newRequest` | Defines the default Intelligent Capture script used when raising a request from an email. |

This is the same script used by the generic Raise New option on the Request List.

### Using a Different Capture Script for Email

If you want to use a different Intelligent Capture script when raising requests from emails, you can configure the following setting:

| Setting | Description |
| --- | --- |
| `app.itsm.progressiveCapture.newRequestFromEmail` | Defines an alternative Intelligent Capture script specifically for requests raised from the Email View. |

This allows you to tailor the questions presented to users when converting emails into requests without affecting the generic Raise New process.

## Employee and Customer Portals

On the Employee and Customer Portals, Intelligent Capture is associated with the request models available through the [Request Catalog](/servicemanager-user-guide/service-portfolio/request-catalog).

A service can contain several request models, each designed to handle a particular type of request.

Each request model can have its own associated Intelligent Capture script, allowing you to collect information relevant to the specific service or request being submitted.

![Request Model](/_books/servicemanager-config/customize/images/request-model-capture.png)

When a user selects a request model from the portal, the associated Intelligent Capture script is initiated.

### Forms That Are Hidden on the Portals

Not every form included in an Intelligent Capture script is necessarily displayed to the user.

Some forms are automatically completed by Service Manager based on the context in which the request is being raised.

For example, when a user raises a request from a service, the **Services Form** is not displayed because Service Manager already knows which service the request relates to.

For more information about the individual forms and their visibility, see [Service Manager Forms](/servicemanager-config/customize/service-manager-capture-forms).

## Identifying the current Intelligent Capture

When working through an Intelligent Capture, you can display additional information about the capture and the current form.

1. Press and hold the **Ctrl + Shift + Alt** keys on your keyboard.
2. A small green triangle appears at the top of the current form.
3. Move your mouse pointer over the green triangle to display the information.

![Capture Form Information](/_books/servicemanager-config/customize/images/capture-form-information.png)

For a customized form, the following information is displayed:

| Information              | Description                                                   |
| ------------------------ | ------------------------------------------------------------- |
| Intelligent capture flow | The name and ID of the Intelligent Capture currently running. |
| Custom form ID           | The identifier of the current customized form.                |
| Prompt message           | The configured prompt message for the form.                   |
| Display name             | The configured display name of the form.                      |
| Description              | The configured description of the form.                       |

> **Tip:** This feature is particularly useful when you are unsure which Intelligent Capture is being used. If a **Switch Capture** node has been used, you can use this information to identify the capture that is now running. It can also help you locate a specific form within the Intelligent Capture Designer when investigating an issue or making configuration changes.
