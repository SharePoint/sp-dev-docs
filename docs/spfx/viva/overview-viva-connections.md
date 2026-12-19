---
title: Extend the SharePoint dashboard with Adaptive Card Extensions
description: Build custom cards with the SharePoint Framework for the SharePoint app in Teams and your SharePoint home site.
ms.date: 12/17/2026
ms.localizationpriority: high
---
# Extend the SharePoint dashboard with Adaptive Card Extensions

The [SharePoint app in Teams](/sharepoint/homesites/sharepoint-app-in-teams-overview) brings your organization's SharePoint home site into Microsoft Teams. Its **SharePoint dashboard** gives people quick access to tools and information. For example, an employee can clock in for a shift or check a training schedule without leaving the dashboard.

Use the **SharePoint Framework (SPFx)** to build custom dashboard cards called **Adaptive Card Extensions (ACEs)**. The Card View shows information and actions on the dashboard. An optional Quick View lets users see more details or complete a task.

Dashboard editors can [add cards and target them to specific audiences](/sharepoint/homesites/create-dashboard). After publishing the dashboard, editors can [add the Dashboard web part to a SharePoint home site](/sharepoint/homesites/use-dashboard-web-part-on-home-site) so people can use the same cards in a browser.

> [!TIP]
> Follow the [Microsoft Learn path for extending the SharePoint dashboard](/training/paths/m365-extend-viva-connections) for hands-on exercises. Some training materials and screenshots still use the former name, Viva Connections.

## Extensibility opportunities

Use [dashboard card design guidance](design/design-intro.md) to decide which actions to show in the Card View and which to move to a Quick View.

To learn more about customizing modern pages in SharePoint with SPFx, see [Overview of SPFx client-side web parts](../web-parts/overview-client-side-web-parts.md) & [Overview of SPFx Extensions](../extensions/overview-extensions.md).

<a id="viva-connections-desktop-experience"></a>

### SharePoint app in Teams on desktop

On desktop, the dashboard appears alongside news and resources. Design the Card View so users can find the most important information at a glance.

![Example of the dashboard alongside news and resources on desktop in 2024.](./images/viva-connections-desktop.png)

<a id="viva-connections-mobile--tablet-experience"></a>

### SharePoint app in Teams on mobile and tablet

On phones and tablets, users select the **Dashboard** tab to access the same cards. Preview your ACE on smaller screens to check that the text is readable and the actions are easy to select.

![Example of the dashboard on a phone and tablet in 2024.](./images/viva-connections-mobile-and-tablet.png)

<a id="start-building-for-microsoft-viva-connections"></a>

## Start building for the SharePoint dashboard

Use these tutorials to build an ACE and connect it to a Teams app:

- [Build your first SharePoint Adaptive Card Extension with SPFx](get-started/build-first-sharepoint-adaptive-card-extension.md)
- [Advanced Card View Functionality](get-started/advanced-card-view-functionality.md)
- [Advanced Quick View Functionality](get-started/advanced-quick-view-functionality.md)
- [Adaptive Card Extensions and Teams Apps](get-started/adaptive-card-extensions-and-teams.md)
- [Microsoft Learn: Create Adaptive Card Extensions for the SharePoint dashboard](/training/modules/sharepoint-spfx-adaptive-card-extension-card-types)
