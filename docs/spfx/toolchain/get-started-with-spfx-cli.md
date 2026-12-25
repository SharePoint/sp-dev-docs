---
title: Get started with the SharePoint Framework CLI
description: Install and verify the SharePoint Framework CLI, create your first React web part, and choose a template for each SPFx component type, including single-page applications.
ms.date: 12/22/2026
ms.localizationpriority: high
ms.topic: how-to
---

# Get started with the SharePoint Framework CLI

Use the SharePoint Framework (SPFx) command-line interface (CLI) to create a project from a template. For example, you can create a React web part for a SharePoint page or a command that acts on selected list items. The CLI generates the starter code, component manifest, package dependencies, and build configuration so you can start working on your feature.

You choose a template and name your component in a single command. You can run the same command in a terminal or a script, which makes it easier for a team to start projects consistently. You don't need to install Yeoman or clone the CLI repository.

> [!IMPORTANT]
> The SPFx CLI is a prerelease tool. Its version is separate from the SPFx version used by a generated project. The server-side dependencies required for single-page applications (SPAs) will roll out in early 2027. SPAs won't function until this rollout is complete, even if you've installed SPFx 1.25 preview packages. The CLI currently supports one SPA per solution.

## Prerequisites

- Install [Node.js](https://nodejs.org/en/download) with npm. The CLI supports Node.js 22.14.0 or later in the 22.x line, 24.12.0 or later in the 24.x line, or 26.x. Choose a version that [your target SPFx release supports](/sharepoint/dev/spfx/compatibility).
- Make sure you can access the npm registry your organization uses and GitHub. The CLI downloads templates from [SharePoint/spfx](https://github.com/SharePoint/spfx) when you list templates or create a project.

You don't need to sign in to Microsoft 365 to generate files from the public templates. To test a component in SharePoint, you need a development site and the appropriate permissions.

## Install and verify the CLI

1. Open a terminal and check that Node.js and npm are available. Both commands should print a version number.

   ```console
   node --version
   npm --version
   ```

1. Install the [SPFx CLI package](https://www.npmjs.com/package/@microsoft/spfx-cli) globally so you can run `spfx` from any project folder.

   ```console
   npm install -g @microsoft/spfx-cli
   ```

1. Verify that your terminal can find the command.

   ```console
   spfx --help
   ```

   The help output lists `create` and `list-templates`. To check which CLI version npm installed, run:

   ```console
   npm list -g @microsoft/spfx-cli --depth=0
   ```

1. Verify that the CLI can retrieve the template catalog.

   ```console
   spfx list-templates
   ```

   Look for `webpart-react` in the **Name** column. The **SPFx Version** column tells you which framework version each template targets.

## Create your first React web part

Open the folder where you keep your projects. Run the following command to create a web part named **Project News** in a new `project-news` folder:

```console
spfx create --template webpart-react --component-name "Project News"
```

The CLI uses the component name to derive the solution name, npm package name, and output folder. It also generates unique identifiers for the component and solution. By default, the CLI writes the files without installing project dependencies.

Open the new project and build it:

```console
cd project-news
npm install
npm run build
```

After a successful build, look in `sharepoint/solution` for the `.sppkg` file. Creating the project and building the package don't deploy it to a tenant or add the web part to a page.

| To change | Start here |
| --- | --- |
| What the web part displays | The React component under `src/webparts` |
| The component identity and supported hosts | The `.manifest.json` file under `src/webparts` |
| The packages and build commands | `package.json` |
| The solution name, version, and package output path | `config/package-solution.json` |

## Choose a component template

Run each example from your **parent projects folder**, not from inside `project-news`. Each command creates a separate project. Choose the example that matches where people will use your component. For more information about the available experiences, see [Overview of the SharePoint Framework](/sharepoint/dev/spfx/sharepoint-framework-overview).

### Web parts

Use a web part when page authors need to place and configure your component on a page. The [Project News example](#create-your-first-react-web-part) uses React. For a web part without a UI framework, choose either a minimal starting point or a more complete TypeScript example.

```console
spfx create --template webpart-minimal --component-name "Welcome Message"
spfx create --template webpart-noframework --component-name "Office Hours"
```

### Extensions

Use an extension to customize an existing SharePoint experience.

**Application Customizer**: Add content to supported page placeholders, such as a site notice in the header.

```console
spfx create --template extension-application-customizer --component-name "Site Notice"
```

**Field Customizer**: Change how a column value appears in a list view. Choose a minimal, plain TypeScript, or React implementation.

```console
spfx create --template extension-fieldcustomizer-minimal --component-name "Priority Label"
spfx create --template extension-fieldcustomizer-noframework --component-name "Progress Bar"
spfx create --template extension-fieldcustomizer-react --component-name "Status Badge"
```

**Form Customizer**: Replace a list item's new, edit, or display form.

```console
spfx create --template extension-formcustomizer-noframework --component-name "Equipment Request"
spfx create --template extension-formcustomizer-react --component-name "Travel Request"
```

**ListView Command Set**: Add an action to the list or library command bar or context menu.

```console
spfx create --template extension-listviewcommandset --component-name "Archive Selection"
```

**Search Query Modifier**: Modify a search query before SharePoint runs it.

```console
spfx create --template extension-search-query-modifier --component-name "Department Search"
```

### Adaptive Card Extensions

Use an Adaptive Card Extension (ACE) to present information or a quick action on a Viva Connections dashboard. Choose a basic card, an image card, a card that emphasizes text, a data visualization, or a search card.

```console
spfx create --template ace-generic-card --component-name "My Tasks"
spfx create --template ace-generic-image-card --component-name "Featured Event"
spfx create --template ace-generic-primarytext-card --component-name "Leave Balance"
spfx create --template ace-data-visualization --component-name "Sales Trend"
spfx create --template ace-search-card --component-name "Find a Policy"
```

### Library components

Use a library component to share code across SPFx solutions rather than copying the same implementation into each project.

```console
spfx create --template library --component-name "Shared Utilities"
```

### Microsoft Copilot components

Use a Copilot component for a custom user interface in Microsoft Copilot. Choose a minimal implementation, plain TypeScript, or React.

```console
spfx create --template copilot-component-minimal --component-name "Order Summary"
spfx create --template copilot-component-noframework --component-name "Shipment Status"
spfx create --template copilot-component-react --component-name "Product Comparison"
```

### Single-page applications (preview)

Choose a [single-page application (SPA)](../single-page-applications/overview.md) when you want a standalone application experience rather than a web part that a page author places on a page. The template generates a `SinglePageApplication` component, not a web part configured for a full-page layout.

> [!NOTE]
> The SPA templates require CLI version `0.1.0-pre.5` or later and a compatible SharePoint host. The preview catalog currently targets SPFx `1.25.0-beta.0` for these templates. Check the catalog before you start because preview versions can change.

List the preview templates:

```console
spfx list-templates --spfx-version next
```

Create a React SPA:

```console
spfx create --template single-page-application-generic-react --component-name "Employee Hub" --spfx-version next
```

Or create an SPA with HTML, CSS, and TypeScript, without React:

```console
spfx create --template single-page-application-generic-noframework --component-name "Visitor Portal" --spfx-version next
```

To verify the result, open the `.manifest.json` file under `src` and confirm that `componentType` is `SinglePageApplication`. Check `package.json` for the version of `@microsoft/sp-single-page-application-base`. Generating the files doesn't create a SharePoint page or change the site's home page.

## Control how the CLI creates projects

The CLI retrieves templates independently of the installed npm package. By default, `spfx list-templates` uses the `version/latest` branch. When you create either official SPA template, the CLI automatically selects `version/next`. The SPA examples specify `next` explicitly to show which catalog they use.

| Option | When to use it |
| --- | --- |
| `--target-dir` | Write the project to a specific folder. Choose a new folder to keep solutions separate. |
| `--solution-name` | Set the solution name independently of the component's display name. |
| `--library-name` | Set the npm package name, for example `contoso-project-news`. This option doesn't change the component type. |
| `--package-manager npm` | Install dependencies as part of project creation. The other choices are `pnpm`, `yarn`, and `none` (the default). |
| `--spfx-version` | Select a published template branch, such as `latest` or `next`. This isn't an arbitrary npm package version. |
| `--local-source` | Read templates from a local folder, for example an approved copy of the `templates` directory. |

For scripted project creation, use `spfx create --help` to review the available options. If your team needs identical starter files across releases, use a reviewed template checkout at a fixed commit with `--local-source`. The `latest` and `next` branches can change over time.

## Troubleshoot installation and project creation

| Symptom | What to check |
| --- | --- |
| Your terminal doesn't recognize `spfx`. | Run `npm list -g @microsoft/spfx-cli --depth=0`. If the package is missing, install it with your active Node.js version. Otherwise, run `npm prefix -g` and check your `PATH`. On Windows, use the prefix folder. On macOS and Linux, use its `bin` subfolder. Reopen the terminal. |
| Help works, but `spfx list-templates` fails. | The CLI is installed. Check GitHub access and your organization's proxy settings, or use an approved local template source. |
| You can't find an SPA template. | List the `next` catalog. If the CLI is older than the template requires, run `npm install -g @microsoft/spfx-cli@latest` and check the installed version again. |
| Project creation succeeds, but `npm install` reports a missing package version. | Run `npm config get registry` from the project folder. Check whether that registry provides the exact versions in `package.json`, especially for preview projects. After resolving access, rerun `npm install` in the existing folder. |

## Related content

- [Build and deploy your first single-page application](../single-page-applications/build-your-first-spa.md)
- [SharePoint Framework CLI concepts and options](sharepoint-framework-cli.md)
- [Set up your SharePoint Framework development environment](/sharepoint/dev/spfx/set-up-your-development-environment)
- [Build your first SharePoint client-side web part](/sharepoint/dev/spfx/web-parts/get-started/build-a-hello-world-web-part)
- [SPFx CLI command reference on GitHub](https://github.com/SharePoint/spfx/blob/main/apps/spfx-cli/README.md)
- [SharePoint Framework CLI source and templates](https://github.com/SharePoint/spfx)
