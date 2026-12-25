---
title: SharePoint Framework solutions governance considerations
description: To get the most benefit from SharePoint Framework solutions, your organization should have an actionable governance plan covering the most important project management considerations.
ms.date: 12/18/2026
ms.localizationpriority: medium
---
# SharePoint Framework solutions governance considerations

Before deploying a SharePoint Framework (SPFx) web part, decide who can publish changes, where its code runs, and what data it can access. For guidance across Microsoft 365, see [SharePoint Framework enterprise guidance](../../enterprise-guidance.md).

## Anatomy of SharePoint Framework solutions

![Diagram illustrating the composition of SharePoint Framework solutions](../../../images/guidance-governance-spfx-structure-schema.png)

By default, the solution package (`.sppkg`) contains the component manifests and static assets. SharePoint Online hosts packaged assets in the app catalog site and can serve them through the Microsoft 365 CDN. Identify any scripts, services, or data sources the web part loads separately.

## Web part code-hosting location considerations

Web parts run in the page as the current user. Review the code and dependencies, including externally hosted scripts that can change independently of the package.

### Is the code-hosting location supported by the organization?

Check all script origins against your organizational policies and [SharePoint Online Content Security Policy](../../content-securty-policy-trusted-script-sources.md).

Before deploying a SharePoint Framework solution package, organizations should ensure that the server used to host the code is a known server approved to be used by the organization.

### Who manages the code-hosting location?

SharePoint Framework solutions execute as a part of the page in the context of the current user. While an organization could do a code review before deploying a solution package, to verify that the code can be trusted, it also should ensure the integrity of the code as long as it's deployed to the tenant. Organizations should have a clear understanding of who manages the hosting location, who and under what circumstances they can modify the files, and what the update approval process looks like. Establishing this information upfront not only helps organizations control the update process, but also lowers the risk of deploying malicious code.

### What is the SLA for the hosting location?

When organizations use Microsoft 365 and SharePoint Online, they rely on the SLA provided by Microsoft. SharePoint Framework solutions that extend the standard capabilities of SharePoint and Microsoft 365 should be deployed to servers that meet or exceed the SLA provided by Microsoft. That way, organizations can ensure that they're able to truly benefit from the added values of their customizations.

### Is the hosting location optimized for performance?

Loading existing libraries from a URL instead of embedding them in the component bundle is the first step to speed up the loading time of SharePoint Framework solutions. To get the most out of it, you want to ensure that the server hosting the different scripts is correctly configured for optimal performance. It should serve all files compressed, and the longer it allows proxies and clients to cache the files, the longer users will load these scripts from their local cache, significantly speeding up loading SharePoint pages containing components.

## Tools and libraries

When building client-side solutions, developers can choose from various libraries such as React, Angular, jQuery, or Knockout. Using an existing JavaScript library makes it easier for developers to build rich solutions. There are differences between how the different libraries work, and often specific knowledge is required to fully understand how to build a solution using the particular library.

Once released to your production tenant, you should ensure that your organization (either your own IT department or a contracted third party) can support the solution. To do this, the support organization should have at least a basic understanding of the library used to build that solution. Also, as you increase the number of libraries that you use across your tenant, the harder it's to support the different solutions. Selecting one or two libraries to use in your organization helps you lower the operational costs. Before deploying a solution to your production tenant, you should ensure that the solution is using only libraries supported in your organization.

## Using external scripts

When using existing JavaScript libraries, developers can either choose to include them in the component code bundle or load them from a URL. Loading libraries from URLs allows developers to optimize SharePoint Framework solutions for performance. Because libraries are loaded from a URL, they don't need to be included in the component bundle, which reduces its size making it load faster. Additionally, by referencing the same libraries across the whole tenant, SharePoint Framework solutions load faster by reusing the previously downloaded scripts from the local cache.

Require a trusted source and a specific library version. Confirm who can replace the script and how to restore a known-good version.

## Approving SharePoint Framework solutions for deployment

Define who reviews and approves packages in the tenant and site collection app catalogs. Review API access separately. In the shared SPFx permission model, delegated grants aren't limited to the web part that requested them. See [Single sign-on and API permissions](../../enterprise-guidance.md#single-sign-on-and-api-permissions).

## SharePoint Framework solutions and no-script sites

SharePoint Online blocks custom scripts on most new sites. Check whether a web part requires custom script before approving it for a restricted site. See [Allow or prevent custom scripts in SharePoint sites](/sharepoint/allow-or-prevent-custom-script).
