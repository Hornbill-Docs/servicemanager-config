# Knowledge for Contacts

Providing access to knowledge for contacts on the Customer Portal extends the benefit of self-help and can deflect requests to the Service Desk.

The first step in providing knowledge to external contacts and companies is to add the **Knowledge Guest Portal** role to the [Customer Portal Configuration](/esp-config/customize/customer-portal/configure-customer-portal#security-settings) as an authorized role.

## Add the Knowledge Guest Portal role

1. In [Platform Configuration](/esp-config/getting-started/using-configuration), select **Customer Portal** under the **Customize** section.
1. On the **Details** tab, scroll down to the **Security Settings** section.
1. In the **Authorized Roles** field, search for and select **Knowledge Guest Portal**.
1. Click **Save Changes**.

Once saved, all contacts who log in to the Customer Portal will have access to the knowledge content that has been made available to them.

:::important
The Knowledge Guest Portal role should only be applied to the Customer Portal as an authorized role. It should never be granted directly to any user or guest account.
:::

## Using knowledge in the Customer Portal

Once the Knowledge Guest Portal role has been added to the Customer Portal, contacts can access knowledge articles in the following ways:

### Browsing knowledge

Contacts can browse knowledge articles by selecting **Knowledge** from the Customer Portal menu. This will display a list of available knowledge bases and some of the most recently added articles. Contacts can select a knowledge base to view the articles within it, or they can use the search bar to find articles by keyword.

![Knowledge Menu item](/_books/servicemanager-config/customer-portal/images/portal-top-menu-bar.png)

By selecting a knowledge base, contacts can view the articles within it. The navigation tree allows contacts to view and expand the topics and articles. Selecting an article will display the full article content.

![Knowledge Base](/_books/servicemanager-config/customer-portal/images/knowledge-base-view.png)
