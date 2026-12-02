---
title: SharePoint Framework Platform & Toolchain Compatibility Reference
description: Find which versions of the SharePoint Framework are compatible with SharePoint platform versions and dependencies including the build toolchain.
ms.date: 11/02/2026
ms.localizationpriority: high
---
# SharePoint Framework Platform & Toolchain Compatibility Reference

As the SharePoint Framework (SPFx) evolves, so do the various development tools and libraries it uses and depends on.

## SPFx compatibility with SharePoint platforms

Because SharePoint Online and the on-premises versions of SharePoint Server have different release cycles for new capabilities, they also support different SPFx capabilities.

SharePoint Online always uses the latest version of the SPFx, but on-premises SharePoint versions only support SPFx versions that match the server-side dependencies of the deployed packages. The following table lists the versions of the SPFx that are supported on the different SharePoint deployments. *Any versions not listed do not support the SPFx.*

|           SharePoint version           | Supported SPFx version |                                   Supported features                                    |
| -------------------------------------- | ---------------------- | --------------------------------------------------------------------------------------- |
| SharePoint Online                      | All                    | All                                                                                     |
| SharePoint Server Subscription Edition | v1.0 - v1.5            | SPFx client-side web parts in classic and modern pages, and extensions in modern pages. |
| SharePoint Server 2019                 | v1.0 - v1.4.1          | SPFx client-side web parts in classic and modern pages, and extensions in modern pages. |
| SharePoint Server 2016 with Feature Pack 2         | v1.0 - v1.1            | SPFx client-side web parts hosted in classic SharePoint pages.                          |

Learn more about SPFx development with SharePoint Server 2016 with Feature Pack 2, SharePoint Server 2019, and SharePoint Server Subscription Edition:

- [SPFx development with SharePoint 2016 Feature Pack 2](sharepoint-2016-support.md)
- [SPFx development with SharePoint Server 2019 and Subscription Edition](sharepoint-2019-and-subscription-edition-support.md)

## SPFx development environment compatibility

As each new version of the SPFx is released, support for newer library versions is updated to ensure the toolset remains current.

> [!IMPORTANT]
> **React Version Compatibility**
>
> Using incompatible React versions can cause silent runtime failures without clear error messages during the build process. Always use the exact React version specified in the compatibility table below for your SPFx version.
>
> When installing React packages, use the `--save-exact` flag to prevent npm from installing newer patch versions:
>
> ```console
> npm install react@18.3.1 react-dom@18.3.1 --save-exact
> ```
>
> This example is for SPFx 1.24. For earlier SPFx releases, use the React version in the corresponding row.

The following table lists the SPFx and compatible versions of common tools and libraries:

For a new **SPFx 1.24** development environment, use **Node.js 26 LTS**. SPFx 1.24 also supports Node.js 22 (22.14.0 or later within the 22.x release line) and Node.js 24. The Node.js column lists supported versions, not their lifecycle status. For earlier SPFx releases, use the versions in their own rows rather than the 1.24 recommendation.

Use [SPFx 1.24.2](release-1.24.2.md) for new projects. This maintenance update corrects the default project scaffolding's release-candidate package references without changing the SPFx 1.24 platform requirements.

|              SPFx               | Node.js       |   TypeScript   |    React    |
| ------------------------------- | ------------- | -------------- | ----------- |
| [1.24.2](release-1.24.2.md)     | v22, v24, v26 | v2.9 - v5.8    | v18.3.1     |
| [1.24.1](release-1.24.1.md)     | v22, v24, v26 | v2.9 - v5.8    | v18.3.1     |
| [1.24.0](release-1.24.0.md)     | v22, v24, v26 | v2.9 - v5.8    | v18.3.1     |
| [1.23.2](release-1.23.2.md)     | v22           | v2.9 - v5.8    | v17.0.1     |
| [1.23.0](release-1.23.0.md)     | v22           | v2.9 - v5.8    | v17.0.1     |
| [1.22.2](release-1.22.2.md)     | v22           | v2.9 - v5.8    | v17.0.1     |
| [1.22.1](release-1.22.1.md)     | v22           | v2.9 - v5.8    | v17.0.1     |
| [1.22.0](release-1.22.0.md)     | v22           | v2.9 - v5.8    | v17.0.1     |
| [1.21.1](release-1.21.1.md)     | v22           | v5.3           | v17.0.1     |
| [1.21.0](release-1.21.0.md)     | v22           | v5.3           | v17.0.1     |
| [1.20.0](release-1.20.0.md)     | v18           | v4.5, v4.7     | v17.0.1     |
| [1.19.0](release-1.19.0.md)     | v18           | v4.5, v4.7     | v17.0.1     |
| [1.18.2](release-1.18.2.md)     | v16, v18      | v4.5, v4.7     | v17.0.1     |
| [1.18.1](release-1.18.1.md)     | v16, v18      | v4.5, v4.7     | v17.0.1     |
| [1.18](release-1.18.0.md)       | v16, v18      | v4.5, v4.7     | v17.0.1     |
| [1.17.4](release-1.17.4.md)     | v16.13+       | v4.5           | v17.0.1     |
| [1.17.3](release-1.17.3.md)     | v16.13+       | v4.5           | v17.0.1     |
| [1.17.2](release-1.17.2.md)     | v16.13+       | v4.5           | v17.0.1     |
| [1.17.1](release-1.17.1.md)     | v16.13+       | v4.5           | v17.0.1     |
| [1.17.0](release-1.17.0.md)     | v16.13+       | v4.5           | v17.0.1     |
| [1.16.1](release-1.16.1.md)     | v16.13+       | v4.5           | v17.0.1     |
| [1.16.0](release-1.16.0.md)     | v16.13+       | v4.5           | v17.0.1     |
| [1.15.2](release-1.15.2.md)     | v12, v14, v16 | v4.5           | v16.13.1    |
| [1.15.0](release-1.15.0.md)     | v12, v14, v16 | v4.5           | v16.13.1    |
| [1.14.0](release-1.14.0.md)     | v12, v14      | v3.9           | v16.13.1    |
| [1.13.1](release-1.13.1.md)     | v12, v14      | v3.9           | v16.13.1    |
| [1.13.0](release-1.13.0.md)     | v12, v14      | v3.9           | v16.13.1    |
| [1.12.1](release-1.12.1.md)     | v10, v12, v14 | v3.7           | v16.9.0     |
| ~~[1.12.0](release-1.12.0.md)~~ | ~~v12, v10~~  | ~~v3.7~~       | ~~v16.9.0~~ |
| [1.11.0](release-1.11.0.md)     | v10           | v3.3           | v16.8.5     |
| [1.10.0](release-1.10.0.md)     | v8, v10       | v3.3           | v16.8.5     |
| [1.9.1](release-1.9.1.md)       | v8, v10       | v2.9           | v16.8.5     |
| [1.8.2](release-1.8.2.md)       | v8, v10       | v2.9           | v16.7.0     |
| [1.8.1](release-1.8.1.md)       | v8            | v2.7, v2.9, v3 | v16.7.0     |
| [1.8.0](release-1.8.0.md)       | v8            | v2.7, v2.9, v3 | v16.7.0     |
| [1.7.1](release-1.7.1.md)       | v8            | v2.4           | v16.3.2     |
| [1.7.0](release-1.7.0.md)       | v8            | v2.4           | v16.3.2     |
| [1.6.0](release-1.6.0.md)       | v6, v8        | v2.4           | v15         |
| [1.5.1](release-1.5.1.md)       | v6, v8        | v2.4           | v15         |
| [1.5.0](release-1.5.0.md)       | v6, v8        | v2.4           | v15         |
| [1.4.1](release-1.4.1.md)       | v6, v8        | v2.4           | v15         |
| [1.4.0](release-1.4.0.md)       | v6            | v2.4           | v15         |
| [1.3.0](release-1.3.0.md)       | v6            | v2.4           | v15         |
| [1.1.0](release-1.1.0.md)       | v6            | v2.4           | v15         |
| [1.0.0](release-1.0.0.md)       | v6            | v2.4           | v15         |

> [!IMPORTANT]
> The SPFx introduced a significant change to the build toolchain starting with the SPFx v1.22 release. The legacy gulp-based toolchain (legacy) was used from SPFx v1.0 - v1.21.1. Learn more in the following articles:
>
> - [SPFx v1.22 release notes](release-1.22.0.md)
> - [Gulp-based Toolchain (legacy)](toolchain/sharepoint-framework-toolchain.md)
> - [Heft-based toolchain (SPFx v1.22.0+)](toolchain/sharepoint-framework-toolchain-rushstack-heft.md)

## See also

- [SPFx Overview](sharepoint-framework-overview.md)
- [Heft-based toolchain (SPFx v1.22.0+)](toolchain/sharepoint-framework-toolchain-rushstack-heft.md)
- [Gulp-based toolchain (legacy)](toolchain/sharepoint-framework-toolchain.md)
- [SPFx development tools and libraries](tools-and-libraries.md)
