---
title: SharePoint Framework enterprise guidance
description: Plan, review, deploy, and maintain SharePoint Framework solutions for SharePoint, Microsoft 365 Copilot, Microsoft Teams, and Outlook.
ms.date: 12/18/2026
ms.localizationpriority: high
---

# SharePoint Framework enterprise guidance

The [SharePoint Framework (SPFx)](sharepoint-framework-overview.md) lets you extend SharePoint, Microsoft 365 Copilot, Microsoft Teams, and Outlook with a common set of development tools. SharePoint Online can host the client-side files in your tenant, and SPFx can use the signed-in user's identity to call Microsoft 365 APIs. You can deploy the same solution package (`.sppkg`) to multiple tenants without operating a separate web server for the user interface.

As an administrator, make three decisions separately: **which code to trust**, **who can use it**, and **which data it can access**. Approving a package doesn't grant API permissions or make a Teams app or Copilot agent available to everyone.

For example, an expense approval solution might display the same form on a SharePoint page, in a Teams tab, and in a Copilot conversation. The development team can share the form and business logic. The administrator still needs to review the API permissions, choose where to deploy each component, and verify that only authorized managers can approve expenses.

## SharePoint Framework in the enterprise

Identify the target apps and users before choosing a deployment scope. The same business requirement can call for different SPFx components.

| Where people work | What to build | What to verify before rollout |
| --- | --- | --- |
| SharePoint pages, lists, and libraries | [Web parts](web-parts/overview-client-side-web-parts.md) for page content and [extensions](extensions/overview-extensions.md) for supported customization points | Which sites need the solution, where extensions are registered, and whether each site needs additional resources. |
| SharePoint dashboard | [Adaptive Card Extensions](viva/overview-viva-connections.md) for the SharePoint app in Teams and the Dashboard web part on a SharePoint home site | Who can add cards, which audiences see them, and whether the underlying data source enforces access. Audience targeting isn't authorization. |
| Microsoft 365 Copilot | [Copilot UX components](copilot/overview-copilot-apps.md) for interactive tasks in a conversation | Licenses, supported clients, agent or plug-in availability, and which actions the user can perform. |
| Microsoft Teams and Outlook | [Teams tabs and personal apps](build-for-teams-overview.md) built with SPFx web parts. Compatible Teams apps can also [run in Outlook](office/overview.md). | The Teams app package, app policies, and behavior in each target client. |

## Building a plan around SharePoint Framework customizations

Maintain an inventory of solutions, including those acquired through the [SharePoint Store](publish-to-marketplace-overview.md). Record the solution ID, version, owner, publisher, deployment scope, target apps, data sources, permissions, and support contact. Use the inventory to answer questions such as which solutions depend on an API permission before you revoke it.

Agree on responsibilities before the first deployment:

- **Business owners and site owners** define the audience, data requirements, and acceptance criteria. Give page authors approved components they can configure without inserting custom scripts.
- **Development teams** document dependencies, external services, and required permissions. Provide a reproducible build, a test plan, and instructions for updating and removing the solution.
- **Administrators** review the package, decide where it's available, and coordinate separate approvals for API access, Teams apps, and Copilot agents or plug-ins.
- **System integrators and independent software vendors** identify who hosts each dependency, who can change it, and how customers receive updates. Agree on incident notification, support, and how to recover the solution or export data when the contract ends.

## Review code, hosting, and data access

Standard SPFx web parts run in the SharePoint page context as the current user. Review the code, dependencies, and external resources before approving a package. An app catalog approval is a decision to trust the code, not a guarantee that the code is safe. Copilot UX components render in an iframe in Copilot. That hosting model isn't the retired SharePoint domain-isolated web part feature.

### Automatic hosting in SharePoint Online

With `solution.includeClientSideAssets` set to `true` in **config/package-solution.json**, the build includes the client-side assets in the `.sppkg`. When you deploy it, SharePoint Online hosts those files in **ClientSideAssets** on the app catalog site. SharePoint serves them directly or through the configured Microsoft 365 content delivery network (CDN). You don't need a separate Azure subscription or CDN just to host the packaged UI.

Automatic hosting covers the packaged files, not custom APIs, databases, or background jobs. Assign an owner for each external service and document its availability, cost, authentication, and data retention requirements.

### Microsoft 365 Public CDN

Files served through the [Microsoft 365 Public CDN](/microsoft-365/enterprise/content-delivery-networks) are accessible anonymously. Use public origins only for assets intended for public access. Never put credentials, client secrets, or confidential data in a browser bundle, even when SharePoint serves it directly.

If a solution loads scripts from a vendor's CDN, the vendor can change those files independently of your app catalog. Review the origins, update process, and recovery options. Test against [SharePoint Online Content Security Policy](content-securty-policy-trusted-script-sources.md) before rollout. Keep versioned copies of externally hosted assets you control.

### Single sign-on and API permissions

SPFx provides single sign-on (SSO) for supported requests. Use `SPHttpClient` for SharePoint REST, [MSGraphClientV3](use-msgraph.md) for Microsoft Graph, and [AadHttpClient](use-aadhttpclient.md) for other APIs secured with Microsoft Entra ID. The framework handles token acquisition. The API still determines what the signed-in user can do.

1. Ask the developer to map each requested permission to a user task. Check whether a narrower permission is sufficient.
1. Review pending and existing grants under **API access** in the SharePoint admin center. A Global Administrator must approve Microsoft Graph and other Microsoft API requests. An Application Administrator can approve requests for third-party APIs registered in the tenant. See [Manage access to Microsoft Entra ID-secured APIs](/sharepoint/api-access).
1. Test with a user who has the required access and one who doesn't. For example, hiding an approval button isn't enough: the expense API must reject an unauthorized approval.

> [!IMPORTANT]
> In the shared SPFx permission model, delegated grants apply to the **SharePoint Online Client Extensibility Web Application Principal**, not just the package that requested them. Other components and scripts using that principal can use the grants in the signed-in user's context. Limiting a package to one site doesn't limit these grants to that site. Review dependencies before granting or revoking access.

## Current status of SharePoint Framework

For new SharePoint Online projects, use the [SPFx 1.24.2 release notes](release-1.24.2.md) together with the [development environment setup](set-up-your-development-environment.md). This maintenance release fixes React 18 dependency conflicts. Updating the generator alone doesn't upgrade existing projects.

For SharePoint Server, select the SPFx version for the installed server product, not the current SharePoint Online toolchain. For example, SharePoint Server Subscription Edition supports SPFx through 1.5. Check the [platform and toolchain compatibility reference](compatibility.md) and the server product lifecycle separately.

### Development model and tooling

For SPFx 1.24.x, use Node.js 26 LTS for new environments, the SharePoint Yeoman generator, and the [Heft toolchain](toolchain/sharepoint-framework-toolchain-rushstack-heft.md). React projects require React and React DOM 18.3.1. The separate [SharePoint Framework CLI](toolchain/sharepoint-framework-cli.md) is a prerelease tool for this baseline.

For existing projects, match the development and build environments to the project's SPFx version. Heft replaced Gulp starting with SPFx 1.22.0. Plan [Gulp-to-Heft migration](toolchain/migrate-gulptoolchain-hefttoolchain.md) and [React 18 upgrades](react-18-upgrade.md) as explicit changes. Commit the dependency lockfile and use the same tool versions in continuous integration as in development.

### Developing and building solutions

Use a development tenant or a dedicated test site with representative permissions and test data. A test site in a production tenant doesn't isolate tenant-wide API grants or app policies.

- **SharePoint:** Test locally served web parts and extensions on real development pages with the [SharePoint Framework Debug Toolbar](debug-toolbar.md). The SharePoint Online workbench retirement date was December 1, 2026. For Adaptive Card Extensions, follow the [SharePoint dashboard guidance](viva/overview-viva-connections.md).
- **Copilot:** Use the [Copilot Workbench](copilot/overview-copilot-apps.md#test-with-the-copilot-workbench) to test the UI. It remains supported. Test the deployed agent separately for tool discovery, user permissions, and behavior in a conversation. Check [Copilot licensing and client availability](copilot/overview-copilot-apps.md#availability) for development and production. Verify mobile availability in your tenant during the [phased rollout](roadmap.md#rolling-out-copilot-ux-components-on-mobile).
- **Teams and Outlook:** Install the packaged app in the test environment and verify navigation, sign-in, and API access in each supported client.

For every host, test the production package without a local development server. Check keyboard navigation, screen reader labels, themes, and what users see when an API is unavailable or access is denied.

## Management capabilities of SharePoint Framework solutions

### SharePoint Framework deployment scopes

Choose the narrowest scope that meets the business need. **Deploying a package to multiple tenants** means each organization deploys its own copy. **Tenant-wide deployment** means making eligible components available across sites within one tenant.

| Requirement | Deployment choice |
| --- | --- |
| Limit a supported solution to one site collection and delegate management | Have a tenant administrator enable a [site collection app catalog](../general-development/site-collection-app-catalog.md). A site collection administrator can then manage the solution within that collection. |
| Centrally manage a solution that needs site-specific installation | Deploy to the tenant app catalog and install the app on the sites that need it. Use site installation when the solution relies on [Feature Framework provisioning](toolchain/provision-sharepoint-assets.md), such as creating a list. |
| Make eligible components available across SharePoint Online sites | Set `skipFeatureDeployment` to `true` in the package configuration to offer the administrator the [tenant-wide deployment option](tenant-scoped-deployment.md). When selected, Feature Framework definitions don't run. |

Making a web part available doesn't add it to a page. For extensions, review the [tenant-wide extension registrations](extensions/basics/tenant-wide-deployment-extensions.md) and where they apply.

### Deploying SharePoint Framework solutions

1. Build and test a versioned `.sppkg`. Record the source revision, dependencies, and any separately hosted assets. Promote the reviewed package from test to production rather than rebuilding it for each tenant.
1. Upload the package to the appropriate app catalog. Review the publisher, asset locations, and scope before enabling it. Review requested API permissions separately.
1. Configure the target tenant's data locations, policies, and licenses. Complete the host-specific steps below for Teams, Outlook, or Copilot.
1. Pilot with representative users before expanding availability. Verify which package version is running, which users can discover it, and which actions succeed or fail.

> [!IMPORTANT]
> **Review unattended deployment pipelines before January 31, 2027.** After the planned cutoff, `Sites.ReadWrite.All` alone won't authorize affected app-only writes to the tenant app catalog, including package uploads, updates, and changes to the **Tenant-Wide Extensions** list. These operations will require `SharePointTenantSettings.ReadWrite.All` on the **Office 365 SharePoint Online** resource, not the similarly named Microsoft Graph permission. This change doesn't apply to an administrator uploading a package interactively. See [Configure app-only permissions for tenant app catalog operations](tenant-app-catalog-app-only-permissions.md).

### Make apps, agents, and plug-ins available

- **Teams and Outlook:** Follow the [Teams app deployment guidance](deployment-spfx-teams-solutions.md). Verify the app manifest, distribution, and policies for the intended users.
- **Copilot declarative agents:** Enable the solution in the tenant app catalog and select **Add to Teams** to sync the initial agent definition. Apply the tenant's agent policies. For a package that combines Copilot UX components and Teams functionality, review the [automatic packaging limitation](copilot/development-and-deployment.md#combined-copilot-and-teams-solutions) before deployment.
- **Copilot Cowork and standard Copilot chat:** SPFx 1.24.x supports [manually packaging Copilot UX components as a plug-in](copilot/package-copilot-ux-component-as-plugin.md). Configure the endpoint for each tenant. Administrators can [manage plug-in availability](/copilot/cowork/cowork-manage-plugins) under **Agents > Tools** in the Microsoft 365 admin center.

### Backing up and restoring SharePoint Framework components

Keep the approved package, source revision, configuration, app manifests, and a known-good build for each release. Back up application data separately. For a vendor-hosted dependency, confirm how the vendor restores a previous version.

- **Update:** Keep solution and component IDs stable. Review changes to permissions, endpoints, and dependencies. Check whether installed site apps need an upgrade. For Copilot, redeploying a component-only update doesn't require another sync if the baseline agent is unchanged. Changes to agent instructions, name, or starter prompts do. See [Decide whether an update needs another sync](copilot/development-and-deployment.md#decide-whether-an-update-needs-another-sync).
- **Recover:** Deploy a known-good implementation with an appropriate package version. Restore matching external assets and configuration. If the agent definition changed, restore and sync it too. Verify the result in each host, including a new Copilot conversation.
- **Retire:** Remove component registrations and app or agent availability, then disable or remove the package as appropriate. Check for remaining page references, shared permissions, data, and backend services. Removing the package doesn't automatically clean up these resources.

## Migrate older customizations

When migrating, separate the user interface from operations that require a server. Use SPFx for supported UI extension points. Keep privileged processing, background jobs, and secrets in a separately secured service.

### Control of scripting capabilities in SharePoint Online

SharePoint Online blocks custom scripts by default on most new sites. [Temporarily allowing custom scripts](/sharepoint/allow-or-prevent-custom-script) isn't a replacement for reviewing and deploying an SPFx solution. Replace Script Editor customizations with supported web parts and extensions where possible. Check whether a component requires custom script before approving it for a restricted site.

Don't depend on the structure or CSS classes of the surrounding SharePoint page. They can change independently of your release. Render within the component's own container and use documented SPFx APIs.

## SharePoint Framework roadmap

Use the [SharePoint Framework roadmap](roadmap.md) to distinguish released features from previews, phased rollouts, and plans. Monitor the Microsoft 365 Message center for tenant-specific changes. Before upgrading, check release notes, dependency compatibility, and retirement notices for every host you use.

## Support and SLA

Assign an owner and agree on response times for custom code, third-party components, and external services. For an incident, record the tenant, affected client, solution version, time, and correlation ID if available. Check Microsoft 365 service health and whether the issue also occurs without the customization.

Use your organization's Microsoft support channel for service issues. Report reproducible SPFx product issues in the [SharePoint developer issue tracker](https://github.com/SharePoint/sp-dev-docs/issues) with a minimal example that excludes tenant data and credentials. Route custom solution issues to the team or vendor responsible for the code.
