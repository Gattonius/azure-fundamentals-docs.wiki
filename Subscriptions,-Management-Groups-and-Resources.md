- **Subscriptions**
    - Logical unit of Azure services that links to an Azure account, which is an identity in Azure Active Directory (Azure AD) or in a directory that Azure AD trusts.
    - Can be used to define boundaries around Azure products, services, and resources:
        - Billing boundary: separate billing reports and invoices for each subscription
        - Access control boundary: access-management policies applied at the subscription level so that separate subscriptions can be createde to reflect different organizational structures
    - Maximum number of Azure ExpressRoute circuits per subscription is 10

![Billing structure](https://github.com/Gattonius/azure-fundamentals-docs/blob/main/Images/billing-structure-overview-expanded.png)

- **Management groups**
    - Level of scope above subscriptions
    - These groups help you manage access, policy, and compliance for multiple subscriptions. All subscriptions in a management group automatically inherit the conditions applied to the management group.
    - 10000 management groups can be supported in a single directory.
    - A management group tree can support up to six levels of depth. This limit doesn't include the root level or the subscription level.
    - Each management group and subscription can support only one parent.
    - Each management group can have many children.
    - All subscriptions and management groups are within a single hierarchy in each directory.

- **Resources**
    - A manageable item that's available through Azure
    - All resources must be in a resource group
    - A resource can only be a member of a single resource group
    - Resources are instances of services that you create, like virtual machines, storage, or SQL databases.

- **Resource groups**
    - A logical container that holds related resources for an Azure solution
    - Resources are combined into resource groups, which act as a logical container into which Azure resources like web apps, databases, and storage accounts are deployed and managed.
    - **Can't be nested**