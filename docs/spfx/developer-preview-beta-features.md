---
title: SharePoint Framework developer preview releases
description: Evaluate an announced SharePoint Framework developer preview separately from your production projects.
ms.date: 12/18/2026
ms.localizationpriority: medium
---

# SharePoint Framework developer preview releases

Use a developer preview to evaluate a prerelease version of the SharePoint Framework (SPFx). To try experimental APIs in a specific release instead, see [Try SharePoint Framework preview capabilities](try-preview-capabilities.md).

> [!CAUTION]
> Preview releases aren't supported in production. Use a separate development environment and test tenant. Installing a generator globally replaces the version available to other projects in that Node.js environment.

## How to determine if a developer preview version is available

Check the [Microsoft 365 Developer Blog](https://devblogs.microsoft.com/microsoft365dev/) for a public preview announcement and release instructions. A roadmap entry or an npm package tag alone doesn't mean a preview is ready for evaluation.

## How to install a developer preview version

Follow the announcement's prerequisites and installation instructions for the specific preview. Create a project in an empty directory and check the generated dependencies in **package.json** before testing. Installing a generator doesn't upgrade existing projects.

When you finish testing, switch back to your stable environment or [reinstall the stable generator](set-up-your-development-environment.md). Changing the generator doesn't convert a preview project to a production project.

## Reporting issues

Report problems in the [SharePoint developer issue tracker](https://github.com/SharePoint/sp-dev-docs/issues). Include the exact preview version, Node.js version, target app, and steps to reproduce the issue.
