---
title: Why the SharePoint Framework?
description: Learn when to use SPFx to build Microsoft 365 experiences with built-in hosting, single sign-on, and reusable components.
ms.date: 12/18/2026
ms.localizationpriority: high
---

# Why the SharePoint Framework?

Use the SharePoint Framework (SPFx) when you want people to work with business data directly in SharePoint, Microsoft 365 Copilot, Microsoft Teams, or Outlook. You can use familiar web tools, share code across apps, and distribute a versioned solution through the SharePoint app catalog.

## Choose where users complete the task

For example, consider a service desk that lets employees submit requests and track their status. You can reuse the request form, validation rules, and API client across several experiences:

- Show open requests in a [SharePoint web part](web-parts/overview-client-side-web-parts.md) or add a list command with an [extension](extensions/overview-extensions.md).
- Display a request count and a quick action on the [SharePoint dashboard](viva/overview-viva-connections.md) with an Adaptive Card Extension.
- Let employees submit a request in a conversation with a [Copilot UX component](copilot/overview-copilot-apps.md).
- Provide a [Teams personal app](build-for-teams-overview.md) that can also [run in Outlook](office/overview.md).

Use the component type, manifest, and deployment steps for each host. Reusing the form doesn't mean the same component manifest works in every app.

## What SharePoint handles for you

- **Hosting:** Include your client-side assets in the `.sppkg` so SharePoint Online hosts them automatically in the tenant. You don't need a separate web server for the form.
- **Single sign-on:** Use SPFx clients to call [SharePoint REST](connect-to-sharepoint.md), [Microsoft Graph](use-msgraph.md), or [APIs secured with Microsoft Entra ID](use-aadhttpclient.md) as the signed-in user. The user's permissions and tenant consent still apply.
- **Distribution:** Deploy the same package to multiple tenants. Each organization controls approval, configuration, API grants, and who can use the solution.

## When you also need a backend

SPFx components run on the client. Keep secrets, privileged operations, and background jobs in a secured service. For example, the form can submit a request, but the service must verify who can approve it and enforce that rule independently of the user interface.

## See also

- [Overview of the SharePoint Framework](sharepoint-framework-overview.md)
- [SharePoint Framework enterprise guidance](enterprise-guidance.md)
- [Set up your development environment](set-up-your-development-environment.md)
