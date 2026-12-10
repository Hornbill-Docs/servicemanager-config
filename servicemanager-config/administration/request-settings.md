---
layout: article-toc
---
# Request Settings

Use Request Settings to control how request features behave in Service Manager. Changes to these global settings apply to all request types.

## Accessing Request Settings

You can find Request Settings in Service Manager Configuration.

* Open Configuration (Ctrl+Shift+F).
* In the search box, type **Request Settings**.
* In the Service Manager section, select **Request Settings**.

## On Hold Settings

Choose which actions are available while a request is on hold. The following actions are enabled by default.

* Update
* Boards
* Cancel (available only to users with permission to cancel requests)

Select the checkboxes for the actions you want to enable while requests are on hold. Clear the checkboxes for the actions you want to disable. Click **Save** to apply the changes.

Click **Revert** to restore the default selections.

## Resolve Settings

Use these settings to control how requests are resolved.

| Setting | Default |
| --- | --- |
| Enable read-only view of the timeline in the Employee Portal on resolved requests.  This prevents the customer of the request from adding comments to entries in the timeline. | OFF |
| Prevent a request from being resolved if it has open activities. | OFF |
| Allow manual Resolve/Close without an owner. | ON |
| Enable the option to action on linked requests against a request through the Resolve tab. | OFF |
| Enable read-only view of the timeline in the Customer Portal on resolved requests. This prevents the customer of the request from adding comments to entries in the timeline. | OFF |

## Customer Section

You can choose which customer attributes appear in the [Customer Details](/servicemanager-user-guide/service-portfolio/requests/overview#customer-information) section on request forms. This helps you ensure your team sees the most relevant information for every request.

![Customer Section](/_books/servicemanager-config/images/request-settings-customer-section.png)

A customer associated with a request is either a user or a contact. You can choose which attributes appear for each customer type.

Use the checkboxes to manage attribute visibility.

* Select the checkboxes for the attributes you want to display.
* Clear the checkboxes for the attributes you want to hide.
* To restore the default configuration, select **Revert to default**.
