---
title: Overview of the SharePoint Framework (SPFx)
description: Learn how to use the SharePoint Framework (SPFx) to extend SharePoint, Microsoft Copilot, Microsoft Teams, and Outlook.
ms.date: 12/23/2026
ms.localizationpriority: high
---

# Overview of the SharePoint Framework

The SharePoint Framework (SPFx) is a client-side extensibility model for **Microsoft 365**. Use familiar web technologies and a common set of development tools to build apps and interactive experiences for SharePoint, Microsoft Copilot, Microsoft Teams, and Outlook.

## Why use SPFx?

SPFx lets you focus on your application's features instead of setting up a web server, building a sign-in flow, or maintaining a separate build for each customer.

- **Automatic hosting in your tenant** – When you include client-side assets in your solution package, SharePoint Online automatically hosts them in the tenant where you deploy the solution. You don't need a separate hosting service for your UI. Tenant administrators control which solutions they approve. Any custom backend services still need their own hosting.
- **One package for multiple tenants** – Build a SharePoint solution package (`.sppkg`) once and deploy it through each tenant's SharePoint app catalog. Keep tenant-specific settings out of your code so you can distribute the same package to multiple customers. Each tenant controls deployment and API permissions independently.
- **Built-in single sign-on (SSO)** – SPFx uses the user's existing Microsoft 365 sign-in. For supported calls to [Microsoft Graph](use-msgraph.md) and [APIs secured with Microsoft Entra ID](use-aadhttpclient.md), SPFx clients acquire tokens automatically. You don't need to implement a separate sign-in flow or embed credentials. Access still depends on tenant consent and the user's permissions.

## What you can build across Microsoft 365

You can reuse your user interface and business logic across apps. For example, the same expense approval form can appear in a Copilot conversation, on a SharePoint page, or in a Teams tab. Choose the component type and configuration for each app:

- **Microsoft Copilot** – Give a declarative agent an interactive interface with [Copilot UX components](copilot/overview-copilot-apps.md) so users can complete tasks directly in a conversation.
- **Microsoft Teams** – Build [tabs and personal apps](build-for-teams-overview.md) with SPFx web parts.
- **Outlook** – [Make a compatible Teams app available in Outlook](office/overview.md) so users can work with it alongside their email.
- **SharePoint** – Customize pages and lists with [web parts](web-parts/overview-client-side-web-parts.md) and [extensions](extensions/overview-extensions.md), add Adaptive Card Extensions to the [SharePoint dashboard](viva/overview-viva-connections.md), or build a [single-page application (preview)](single-page-applications/overview.md) with its own layout and navigation.

Start with the [SharePoint Framework development environment and generator](set-up-your-development-environment.md). Tooling extensions, such as the [SharePoint Framework Toolkit](https://pnp.github.io/vscode-viva/), can assist with supported scenarios; check their SPFx and component-type requirements.

The following [reference solution](https://github.com/pnp/spfx-reference-scenarios/tree/main/samples/contoso-retail-demo/) shows how to reuse code across Microsoft 365 apps. Test your solution in each app it targets.

![Use SharePoint Framework solutions across multiple Microsoft 365 apps.](../images/overview/spfx-across-apps.png)

Use SPFx to extend Microsoft Copilot by building [Copilot UX components](./copilot/overview-copilot-apps.md), generally available with SPFx 1.24 on October 28, 2026. A solution packages interactive UI components that render inside a Copilot conversation together with a declarative agent definition, and deploys through the SharePoint app catalog. See the [licensing and supported-client requirements](./copilot/overview-copilot-apps.md#availability), including the Copilot add-on license and the phased mobile rollout.

![Examples of Copilot uX components.](../images/overview/copilot-ux-components-docs.png)

Follow [Develop and deploy Copilot UX components](copilot/development-and-deployment.md) for initial agent sync and later runtime-discovered updates. Explore [SPFx web part samples](https://pnp.github.io/sp-dev-fx-webparts/) and [Copilot UX component samples](https://aka.ms/spfx/copilot/samples) for host-specific examples.

Copilot UX components are supported in the SharePoint Store starting with SPFx 1.24 GA. See [Publish SharePoint Framework applications to the marketplace](publish-to-marketplace-overview.md) for submission, licensing, and supported-client guidance.

Use SPFx to [extend the SharePoint dashboard](./viva/overview-viva-connections.md) with Adaptive Card Extensions. Users can access the dashboard in the [SharePoint app in Teams](/sharepoint/homesites/sharepoint-app-in-teams-overview) and through the Dashboard web part on a SharePoint home site.

![Example of SharePoint Framework customizations for the SharePoint dashboard.](../images/overview/viva-spfx-extensibility.png)

Build an [SPFx single-page application (SPA)](single-page-applications/overview.md) when you want to control the entire layout and navigation instead of adding a web part to a page. For example, employees can submit expenses, review receipts, and track approvals without reloading the app. SharePoint Online hosts the packaged UI in your Microsoft 365 tenant and uses each employee's existing sign-in and permissions.

![Example of SPFx powered SPA solutions.](../images/overview/spfx-spas-docs.png)

> [!IMPORTANT]
> SPAs won't run until the server-side rollout planned for early 2027 is complete and the feature is enabled in your tenant. Installing SPFx 1.25 preview packages alone doesn't enable SPAs.

In addition to Microsoft 365, the SPFx is supported and can be used to customize SharePoint on-premises deployments going back to SharePoint Server 2016.

To learn more about where developers can use SPFx, see [Supported extensibility platforms](supported-extensibility-platforms-overview.md).

## Key features of the SharePoint Framework

The following are some of the key features included as part of the SPFx:

- It runs in the context of the current user and connection in the browser. SharePoint page customizations run in the page, while Copilot UX components are hosted in an iframe in the Copilot canvas.
- SharePoint page controls are rendered in the page DOM; Copilot UX components render in their host iframe.
- The controls are responsive and accessible by nature.
- It enables the developer to access the lifecycle in addition to **render**, **load**, **serialize** and **deserialize**, **configuration changes**, and more.
- It's framework-agnostic. You can use any JavaScript web framework that you like including, but not limited to, React, Handlebars, Knockout, Angular, and Vue.js.
- The developer toolchain is based on popular open-source client development tools such as npm, TypeScript, Yeoman, webpack, and Heft.
- Performance is reliable.
- End users can use SPFx client-side solutions that are approved by the tenant administrators (or their delegates) on all sites, including self-service team, group, or personal sites.
- SPFx web parts can be added to both classic and modern pages.
- SPFx web parts can run as Teams tabs and personal apps. Compatible Teams apps can also run in Outlook.
- SPFx Copilot UX components let users complete tasks in a Microsoft Copilot conversation.
- SPFx Adaptive Card Extensions (ACEs) add custom cards to the SharePoint dashboard.
- SPFx single-page applications (preview) let you control the entire app layout and switch views without reloading the page.

SPFx provides clients for authenticated requests: use `SPHttpClient` for SharePoint REST APIs, `MSGraphClientV3` for Microsoft Graph, and `AadHttpClient` for other APIs secured with Microsoft Entra ID.

If you're moving from C# to client-side development, TypeScript lets you use familiar concepts such as interfaces and static types. See [Connect to SharePoint APIs](connect-to-sharepoint.md) to learn how to work with SharePoint data from SPFx.

> [!IMPORTANT]
> The SharePoint page [HTML DOM](https://www.w3.org/TR/WD-DOM/introduction.html) is not an API. You should avoid taking any dependencies on the page DOM structure or CSS styles, which are subject to change and potentially break your solutions. SharePoint Framework provides a rich API to customize the SharePoint experience in reliable ways and is the only supported means to interact with the SharePoint page HTML DOM.

> [!NOTE]
> All supported scenarios for SharePoint Framework are included in the documentation. Any scenario which is not covered in the documentation, is considered as unsupported. If you need to validate the supportability of your planned scenario, please use the available Microsoft support channels.

## SharePoint Framework license

The SharePoint Framework components are licensed under this [Microsoft EULA](https://aka.ms/spfx/license).

## Questions, issues, and community

To ask a question, report an SPFx issue, or share feedback about the documentation, search the [SharePoint/sp-dev-docs issues list on GitHub](https://github.com/SharePoint/sp-dev-docs/issues). If you don't find an existing discussion, open a new issue.

Join the [Microsoft 365 & Power Platform community](https://aka.ms/community/home) to attend community calls, share what you're building, and contribute to open-source projects.

## See also

- [Overview of SharePoint client-side web parts](./web-parts/overview-client-side-web-parts.md)
- [Overview of SharePoint Framework Extensions](./extensions/overview-extensions.md)
- [Overview of Copilot UX components](./copilot/overview-copilot-apps.md)
- [Get started with the SharePoint Framework CLI (preview)](toolchain/get-started-with-spfx-cli.md)
- [Build single-page applications with SharePoint Framework (preview)](single-page-applications/overview.md)
- [SharePoint development](/sharepoint/dev)
- [SharePoint glossary](../general-development/sharepoint-glossary.md)
