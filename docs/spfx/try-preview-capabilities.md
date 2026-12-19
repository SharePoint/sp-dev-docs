---
title: Try SharePoint Framework preview capabilities
description: Choose between a SharePoint Framework developer preview and experimental APIs, and verify which packages your test project uses.
ms.date: 12/18/2026
ms.localizationpriority: medium
---

# Try SharePoint Framework preview capabilities

Start with the [SharePoint Framework (SPFx) roadmap](roadmap.md) and the release notes for the feature you want to test. A roadmap entry alone doesn't mean that a package is available or that your tenant has received a feature.

> [!IMPORTANT]
> Use preview capabilities only for evaluation in a separate project and development tenant. Production use isn't supported. Preview APIs can change or be removed before general availability.

## What are SharePoint Framework preview features?

Choose the approach that matches the feature's documentation:

| What you want to try | What to use |
| --- | --- |
| An announced SPFx developer preview | Follow the instructions for [SharePoint Framework developer preview releases](developer-preview-beta-features.md). |
| Experimental APIs documented for a specific SPFx release | Use `--plusbeta` only if that generator and the required packages support it. This option doesn't install the next generator release. |
| A production solution | Use the stable generator and dependencies described in [Set up your development environment](set-up-your-development-environment.md). |

## Create SharePoint Framework projects using preview features

Check the [compatibility requirements](compatibility.md) and any prerequisites in the preview announcement. In an empty project folder, check the options available in your installed generator:

```console
yo @microsoft/sharepoint --help
```

If the feature instructions specify `--plusbeta` and the generator supports it, run:

```console
yo @microsoft/sharepoint --plusbeta
```

Review **package.json** and the lockfile for the expected preview dependencies. A version ending in `-plusbeta` identifies a package with experimental APIs, not a general-purpose npm tag for all SPFx packages. If the required packages aren't published for your version, don't substitute packages from another SPFx release.

Test the feature in its intended host. Before moving code into a production project, verify that the APIs are generally available, use stable dependencies, and rebuild and retest the solution.
