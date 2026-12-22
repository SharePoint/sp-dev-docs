---
title: Overview of SharePoint Framework single-page applications (preview)
description: Build responsive enterprise apps, dashboards, and integration experiences hosted in SharePoint, with built-in SSO, permissions, storage, and governance.
ms.topic: concept-article
ms.date: 12/22/2026
ms.localizationpriority: high
---

# Overview of SharePoint Framework single-page applications (preview)

A SharePoint Framework (SPFx) single-page application (SPA) gives you control of the application layout and navigation while SharePoint provides automatic hosting in the customer's tenant, the user's existing Microsoft 365 identity, and access to content. SPFx is framework-agnostic: you can build a responsive experience with any JavaScript library or framework, such as React, or use HTML, CSS, and TypeScript without a UI framework.

> [!IMPORTANT]
> The server-side dependencies required for SPAs will roll out in early 2027. SPAs won't function until this rollout is complete, even if you've installed SPFx 1.25 preview packages. Your tenant must have the feature enabled. The [SPFx CLI](../toolchain/sharepoint-framework-cli.md) currently supports one SPA per solution. Create a separate solution for each app.

## When to choose an SPA

Consider a team that tracks equipment in a SharePoint list. If people only need to see available equipment on an existing page, build a web part. If they need to search inventory, compare items, submit a request, and track its status without leaving the app, build an SPA. You can switch views and keep the user's selections without reloading the page.

| Choose | When you want to |
| --- | --- |
| A web part | Let page authors place and configure a component alongside other content. |
| A single part app page | Dedicate a SharePoint page to a web part that supports that layout. |
| A single-page application | Give users a complete application with its own layout, views, and navigation in SharePoint, and reuse its UI component in Microsoft Copilot, Teams, and Outlook through host-specific implementations. |

### Reach users in Microsoft Copilot, Teams, and Outlook

With the appropriate host-specific implementations, you can expose the same Microsoft 365 hosted UI component in Microsoft Copilot, Teams, and Outlook. Users can complete tasks inside the app where they already work, without switching to a separate SharePoint browser tab. The application assets remain hosted in the customer's Microsoft 365 tenant, with the same underlying SharePoint identity, permissions, and content.

Configure and deploy the appropriate host app integration for each experience. Sharing the SPA's SharePoint URL doesn't by itself configure an experience in Microsoft Copilot, Teams, or Outlook. Reuse your application logic, and adapt the layout and navigation to the host and available screen space.

> [!NOTE]
> Cross-host exposure is a matter of implementation. You can build one reusable UI component and its business logic, then expose it as a SharePoint SPA and through host-specific implementations for [Microsoft Copilot](../copilot/overview-copilot-apps.md), [Teams](../build-for-teams-overview.md), and [Outlook](../office/overview.md). Provide the appropriate host-specific entry points, manifests, permissions, and packaging for each experience. The SPA manifest alone doesn't make the component directly runnable in every host.

## Why build on SharePoint?

An SPFx SPA combines a custom application experience with services the customer already uses in Microsoft 365. Instead of operating a separate frontend, you deploy the application into the customer's Microsoft 365 tenant and focus on its business features.

| Benefit | What SharePoint provides |
| --- | --- |
| Automatic tenant hosting at no additional cost | Hosting the SPA's packaged UI assets is included with the customer's standard Microsoft 365 license that includes SharePoint Online. Deploy the solution through the SharePoint app catalog; SharePoint automatically hosts the UI assets, with no additional frontend hosting fees or need for a separate web server or hosting plan. |
| Automatic authentication with single sign-on (SSO) | Reuse the user's Microsoft 365 sign-in without building a separate sign-in flow. SPFx clients acquire tokens for supported Microsoft Graph and Microsoft Entra secured API calls, subject to consent and permissions. |
| Existing permissions | Access SharePoint content in the signed-in user's context. SharePoint enforces site, list, library, and item permissions; opening the app doesn't grant additional access. |
| Built-in storage | Use lists for structured business records and libraries for documents, photos, and other files. Build on SharePoint metadata, version history, and APIs instead of provisioning separate storage for content that fits this model. |
| Compliance and labeling | Keep SharePoint content governed by the customer's configured [retention policies and labels](/purview/retention-policies-sharepoint) and [sensitivity labels for supported files](/purview/sensitivity-labels-sharepoint-onedrive-files). |
| Centralized approval, deployment, and governance | Use the existing SPFx governance model: tenant administrators or their delegates review and approve solutions through the SharePoint app catalog, then centrally manage deployment, updates, and availability of apps and experiences. Additional API permissions follow the existing administrator approval process. Each customer tenant controls deployment and permissions independently. |
| Cross-tenant deployment support | Create a versioned SharePoint solution package (`.sppkg`) once and deploy the same tested package across customers' Microsoft 365 tenants for a consistent implementation. Keep tenant-specific settings configurable and complete each tenant's approval and setup. See [Package once and deploy consistently](#package-once-and-deploy-consistently). |
| Agentic coding with pro-code output | Describe the experience in natural language and use a coding agent to produce pro-code UI and business logic with the industry-standard web stack, without requiring a proprietary programming model. Review, test, version, and maintain the generated source with familiar web development tools. See [Build with agentic coding](#build-with-agentic-coding). |

> [!NOTE]
> Additional charges can apply to the APIs and services your implementation uses. For example, the [Microsoft Work IQ API](/microsoft-365/copilot/extensibility/work-iq/api-overview#licensing-requirements) uses usage-based billing through Copilot Credits. Other metered Microsoft 365 APIs, custom backends, and separately licensed services can also add costs. Required host licenses, such as the [Copilot add-on license](../copilot/overview-copilot-apps.md#licensing-and-costs), still apply; these are separate from SharePoint frontend hosting.

An externally hosted app can also use SharePoint APIs and Microsoft 365 identity, but you must host its frontend and configure its identity integration. SPFx brings these pieces together in the customer's existing SharePoint environment.

Compliance capabilities depend on licensing, configuration, and content type. Creating an SPA doesn't configure policies or automatically apply labels. Custom backend services and external data sources still need their own hosting, authorization, and governance.

## What you can build

Design responsive experiences for phones, tablets, and desktops, whether users access the app in SharePoint or through an embedded host. Adapt the full application layout, navigation, and primary actions to the device and task, rather than only shrinking a desktop page. Test each host and device combination you intend to support. For example:

**Frontline worker operations and inspections.** Give store associates, warehouse staff, or field technicians a task-focused experience in Microsoft Copilot, Teams, and Outlook. Adapt the full experience to how each worker uses their device:

- **Phone:** Show the next assigned check, guide the worker through one step at a time, and make fault reporting and photo uploads easy to reach with large touch targets.
- **Tablet:** Place an inspection checklist alongside equipment details, reference manuals, or photos so workers can consult information while recording results.
- **Desktop:** Give coordinators a multi-pane workspace to filter the issue queue, review evidence, and update assignments without losing their place.

Store inspection records in lists and photos and manuals in libraries. These are different layouts for the same application and underlying data, not separate apps for each device.

**Operations and business dashboards.** Turn request queues, inventory levels, or project health data into an interactive workspace. On desktop, show filters, charts, and an editable details panel side by side. On mobile, prioritize key indicators and urgent actions. Dispatchers can update a request without losing their current filter.

<!-- Image placeholder: Operations dashboard showing a filtered request queue, details pane, and equipment photo. -->

**Enterprise case management.** Guide procurement requests, supplier reviews, or customer escalations through a multi-step experience. Keep case records in lists and supporting contracts and correspondence in libraries. Reviewers compare documents on desktop, while approvers use a focused mobile view to review their assigned requests. Expose the review experience in Microsoft Copilot, Teams, and Outlook so approvers can work without opening a separate SharePoint browser tab.

**Integration applications.** Bring CRM account details, ERP order status, or service-desk records together with SharePoint project documents and Microsoft Graph calendar data through approved APIs. Give desktop users a consolidated workspace across systems and mobile users a focused view of the information they need for their next customer visit.

**Employee and departmental portals.** Combine policies in a document library with onboarding tasks in a list. On desktop, present the checklist and selected policy side by side. On mobile, guide employees through their next task. Save progress without sending users to a different site.

<!-- Image placeholder: Employee portal with an onboarding checklist and the selected policy open side by side. -->

For direct access, share the deployed app's SharePoint URL in site navigation or a message. Users follow the link to the app in its SharePoint site context. Sharing the link doesn't grant access to the site or its data.

## How SharePoint hosts your application

The CLI generates a `SinglePageApplication` manifest and an entry point that extends `BaseSinglePageApplication`. When someone opens the app URL, SharePoint uses the component ID to find the application. SPFx supplies a DOM element for rendering and a context that includes the current user and site. Your code renders the experience and releases resources when SharePoint disposes of the application.

The same application can use the current site's URL rather than a hard-coded tenant address. For example, an equipment app can read the **Equipment** list in the site where it opens.

Pre-create the expected lists and columns and configure their permissions, or implement first-run setup in the SPA that checks for and provisions missing resources when the app is first accessed on a site. Programmatic setup runs within the signed-in user's site permissions and doesn't elevate access. If the user lacks the required permissions, explain the missing setup and ask a site owner or administrator to complete it.

## Connect to data securely

SPFx uses the signed-in user's identity. You don't need to build a second sign-in form for SharePoint. Choose the client that matches your data source:

- **SharePoint lists and libraries:** Use `SPHttpClient` for SharePoint REST calls in the user's context. Handle missing data and denied access separately.
- **Microsoft Graph:** Use `MSGraphClientV3` for Microsoft 365 data. Request only the delegated permissions your feature needs.
- **Custom APIs:** Use `AadHttpClient` for APIs protected by Microsoft Entra ID. Configure the API to validate tokens, enforce authorization, and allow requests from the intended browser origins.

Request administrator approval for additional permissions when required. Never put a client secret or private API key in a browser bundle. If an integration needs credentials or application-only access, call a secured backend that checks the caller's permissions.

## Build with agentic coding

SPFx SPAs are a strong fit for agentic coding. Explain the business scenario in natural language, and use a coding agent to turn it into a pro-code implementation using HTML, CSS, JavaScript or TypeScript, and any JavaScript library or framework you choose. Your UI and business logic use the industry-standard web stack rather than a proprietary programming model. You can review, test, version, and maintain the source with familiar web development tools.

Start with a working CLI project. Describe the user task, your SharePoint schema, target devices, and the behavior you expect in natural language. For example, give a coding agent this prompt:

> In this SPFx SPA, add a list of available equipment from the current site's Equipment list. Read the Title and Status columns. Use the site's SPFx context, not a hard-coded URL. Provide a keyboard-accessible details view and distinct loading, empty, and access-denied states. Keep the first version read-only. Add tests for each state.

Review the generated TypeScript, API calls, and requested permissions. Test with a user who can read the list and another who can't. Before adding editing, confirm that the service enforces permissions even when a user bypasses the UI.

### Package once and deploy consistently

After review and validation, use the project's build scripts to build the SPFx solution and package it as a versioned `.sppkg` file. Deploy the same tested package through each customer's SharePoint app catalog, subject to that tenant's approval process. Each deployment uses the same application code and version, giving you a consistent implementation without regenerating the app for each tenant.

Keep tenant-specific settings configurable rather than hard-coding tenant URLs or identifiers. Provision the expected data and configure permissions and API consent in each tenant, then validate the same workflows against that environment's data and policies.

## Next steps

- [Build and deploy your first single-page application](build-your-first-spa.md)
- [Get started with the SharePoint Framework CLI](../toolchain/get-started-with-spfx-cli.md)
- [Use the AadHttpClient and MSGraphClient in SPFx solutions](../use-aadhttpclient.md)
