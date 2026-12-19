---
title: Design guidance for SharePoint dashboard cards
description: Design Card Views and Quick Views for Adaptive Card Extensions on the SharePoint dashboard.
ms.date: 12/17/2026
ms.localizationpriority: high
---
# Design guidance for SharePoint dashboard cards

Use the SharePoint Framework (SPFx) to [build custom cards for the SharePoint dashboard](../overview-viva-connections.md). Design each card for both the [SharePoint app in Teams](/sharepoint/homesites/sharepoint-app-in-teams-overview) and the [Dashboard web part on a SharePoint home site](/sharepoint/homesites/use-dashboard-web-part-on-home-site).

> [!IMPORTANT]
> For guidance on designing SharePoint pages, see [Designing great SharePoint experiences](/sharepoint/dev/design/design-guidance-overview).

## Overview

### Intro

Use this toolkit to help you design custom cards for your dashboard. You'll learn the structure of cards, how users can interact with them, and the design principles to help you make them attractive and engaging for mobile and desktop use.

To learn more about how to create custom cards, see [Getting Started - Adaptive Cards](/adaptive-cards/authoring-cards/getting-started).

### What is a Dashboard?

The SharePoint dashboard brings together the tools and information employees need. Dashboard editors can [target cards to different audiences](/sharepoint/homesites/create-dashboard) based on their roles.

With Adaptive Card Extensions (ACEs), users can complete a task directly on the card (the Card View) or open a Quick View from the Card View.

![Dashboard in mobile and in Desktop view](../../../images/viva-design/viva-design_dashboard_overview.jpg)

## Types of cards

ACEs are implemented using two types of cards: the Card View and an optional Quick View card(s).

### Card View

The Card View is the primary view of an ACE. It's the part users see on the SharePoint dashboard.

![Example of the dashboard on a phone and tablet in 2024.](../images/viva-connections-mobile-and-tablet.png)

### Quick View

The Quick View card is displayed when a user performs an action, such as selecting a button on the Card View. The Quick View enables users to take action or view additional information about the content shown in a Card View.

![Screenshot of the search card, primary button, and secondary button interactions.](../../../images/viva-design/img-search-template.png)

Quick View cards can be implemented using Adaptive Cards or using HTML.

## Resources

- [Adaptive Card samples](https://aka.ms/adaptivecards/samples)
- [Fluent UI](https://developer.microsoft.com/fluentui#/)
- [Fluent Theme designer](https://fluentuipr.z22.web.core.windows.net/heads/master/theming-designer/index.html)
- [AC Designer](https://adaptivecards.io/designer/)
