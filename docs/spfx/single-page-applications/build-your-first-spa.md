---
title: Build and deploy your first SharePoint Framework single-page application (preview)
description: Create a React SPA with the SPFx CLI, display the current user and site, debug in SharePoint, and deploy the package to the app catalog.
ms.topic: tutorial
ms.date: 12/22/2026
ms.localizationpriority: high
---

# Build and deploy your first SharePoint Framework single-page application (preview)

In this tutorial, you build **Simple**, a React [single-page application (SPA)](overview.md) that greets the signed-in user and links to the current SharePoint site. You run the app twice on the same site: first with scripts served from your computer, and then with the deployed package and your development server turned off.

> [!IMPORTANT]
> The server-side dependencies required for SPAs will roll out in early 2027. SPAs won't function until this rollout is complete, even if you've installed SharePoint Framework (SPFx) 1.25 preview packages. Installing preview packages doesn't enable the feature in your tenant. The CLI currently supports **one SPA per solution**. Start a new solution for each SPA.

Here's the result during local development. Your name, site title, and site URL come from SharePoint.

![Simple running in SharePoint with a personalized greeting, local environment message, site link, and learning resources.](media/simple-local.png)

## Prerequisites

- [Set up your development environment](../set-up-your-development-environment.md) with a supported Node.js version and npm. You don't need the Yeoman generator for this tutorial.
- [Install and verify the SPFx CLI](../toolchain/get-started-with-spfx-cli.md). Use `@microsoft/spfx-cli` version `0.1.0-pre.5` or later.
- After the server-side rollout is complete, choose an existing SharePoint Online development site in a preview-enabled tenant. Sign in with an account that can debug SPFx components on that site. The examples use `https://contoso.sharepoint.com/sites/spatest`.
- For deployment, arrange access to the [SharePoint app catalog](../set-up-your-developer-tenant.md) or ask your administrator to deploy the package. If you install the app only on your test site, you also need permission to add apps there.

## 1. Create the React SPA

In a terminal, open the parent folder for your projects. Make sure it doesn't already contain a `simple` folder.

```console
spfx list-templates --spfx-version next
spfx create --template single-page-application-generic-react --component-name Simple --spfx-version next
cd simple
npm install
```

`next` selects the preview template catalog. This tutorial uses the template targeting `1.25.0-beta.0`. Check the version of `@microsoft/sp-single-page-application-base` in `package.json`. The CLI generates the files, and `npm install` downloads the dependencies.

Open the `simple` folder in your code editor. Keep the generated configuration and manifest. You'll replace the contents of the source files shown below and add one image:

```text
src/
  assets/welcome-light.png
  components/Simple.module.scss
  components/Simple.tsx
  loc/Simple/en-us.js
  loc/SimpleSinglePageApplicationStrings.d.ts
  simple-single-page-application.manifest.json
  SimpleSinglePageApplication.tsx
```

## 2. Identify the app and choose the test site

1. Open `src/simple-single-page-application.manifest.json`. Verify that `componentType` is `SinglePageApplication`. Copy the top-level `id` without quotes or braces. This GUID identifies your **component**. Don't use the solution or feature ID from `config/package-solution.json`.
1. Open `config/serve.json`. Find `initialPage`. The CLI includes your component ID in this URL. Replace `https://{tenantDomain}` with the full URL of your test site, including its managed path, without a trailing slash. Don't include `/SitePages/Home.aspx`.
1. Keep the `/_layouts/15/PortableComponent.aspx` path and both query parameters. The following example uses a sample GUID. Keep **your own** ID throughout the tutorial.

```json
{
  "$schema": "https://developer.microsoft.com/json-schemas/spfx-build/spfx-serve.schema.json",
  "port": 4321,
  "https": true,
  "initialPage": "https://contoso.sharepoint.com/sites/spatest/_layouts/15/PortableComponent.aspx?componentType=SinglePageApplication&componentId=8a0cef95-00ce-413d-a6e5-8171bc230e20"
}
```

The site portion determines the SharePoint context. `PortableComponent.aspx` hosts the application. The component type and ID tell SharePoint what to load. Save this URL for the deployment test.

<!-- Image placeholder: Manifest id and matching componentId in serve.json, with the site path highlighted. -->

## 3. Add the welcome image and messages

Create `src/assets` in your project. Download [welcome-light.png](https://github.com/SharePoint/sp-dev-docs/blob/main/assets/spa/welcome-light.png) from this documentation repository's `assets/spa` folder on GitHub and copy it to `src/assets/welcome-light.png`. Use the image file, not the screenshot of the completed app.

Replace `src/loc/Simple/en-us.js` with these messages. A different message for each script source helps you verify deployment. If your template uses a different folder, follow the `localizedResources` mapping in `config/config.json`.

```javascript
define([], function () {
  return {
    AppLocalEnvironmentSharePoint: "The app is running on your local environment as a SharePoint single-page app",
    AppSharePointEnvironment: "The app is running on SharePoint as a single-page app",
    SiteContextLabel: "Running in the context of this site:"
  };
});
```

Replace `src/loc/SimpleSinglePageApplicationStrings.d.ts` so TypeScript recognizes the same keys:

```typescript
declare interface ISimpleSinglePageApplicationStrings {
  AppLocalEnvironmentSharePoint: string;
  AppSharePointEnvironment: string;
  SiteContextLabel: string;
}

declare module 'SimpleSinglePageApplicationStrings' {
  const strings: ISimpleSinglePageApplicationStrings;
  export = strings;
}
```

## 4. Build the welcome view

Replace `src/components/Simple.module.scss`. These styles center the greeting, keep the image within the available width, and use SharePoint theme colors.

```scss
.simple {
  overflow: hidden;
  padding: 1em;
  color: "[theme:bodyText, default: #323130]";
}

.welcome {
  text-align: center;
}

.welcomeImage {
  width: 100%;
  max-width: 420px;
}

.links {
  a {
    text-decoration: none;
    color: "[theme:link, default:#03787c]";

    &:hover {
      text-decoration: underline;
      color: "[theme:linkHovered, default: #014446]";
    }
  }
}
```

Replace `src/components/Simple.tsx`. The React component receives four properties. It doesn't need to know how SharePoint supplies them.

```tsx
import * as React from 'react';
import * as strings from 'SimpleSinglePageApplicationStrings';
import styles from './Simple.module.scss';
import welcomeLight from '../assets/welcome-light.png';

export interface ISimpleProps {
  userDisplayName: string;
  siteTitle: string;
  siteUrl: string;
  environmentMessage: string;
}

export default function Simple({
  userDisplayName, siteTitle, siteUrl, environmentMessage
}: ISimpleProps): React.ReactElement {
  return (
    <section className={styles.simple}>
      <div className={styles.welcome}>
        <img alt="" src={welcomeLight} className={styles.welcomeImage} />
        <h2>Well done, {userDisplayName}!</h2>
        <div>{environmentMessage}</div>
        <div>
          {strings.SiteContextLabel} <strong>{siteTitle}</strong> (<a href={siteUrl}>{siteUrl}</a>)
        </div>
      </div>
      <div>
        <h3>Welcome to SharePoint Framework!</h3>
        <p>
          The SharePoint Framework (SPFx) is a pro-code extensibility model for Microsoft 365,
          enabling you to build solutions for Microsoft Copilot, SharePoint, Microsoft Teams,
          and Outlook. It provides automatic single sign-on, automatic hosting, and industry-standard tooling.
        </p>
        <h4>Learn more about SPFx and join the community:</h4>
        <ul className={styles.links}>
          <li><a href="https://aka.ms/spfx" target="_blank" rel="noreferrer">SharePoint Framework (SPFx)</a></li>
          <li><a href="https://aka.ms/spfx/copilot" target="_blank" rel="noreferrer">Build for Microsoft Copilot with SPFx</a></li>
          <li><a href="https://aka.ms/community/calls" target="_blank" rel="noreferrer">Join the Copilot, Microsoft 365 &amp; Power Platform community calls</a></li>
          <li><a href="https://aka.ms/community/samples" target="_blank" rel="noreferrer">Explore Copilot, Microsoft 365 &amp; Power Platform samples</a></li>
          <li><a href="https://aka.ms/community/home" target="_blank" rel="noreferrer">Join the community to learn, share, and connect</a></li>
        </ul>
      </div>
    </section>
  );
}
```

## 5. Connect React to the SharePoint context

Replace `src/SimpleSinglePageApplication.tsx`. The entry point reads the current user and web from `pageContext`. It checks `isServedFromLocalhost` to choose the message. The page itself runs in SharePoint in both cases.

```tsx
import * as React from 'react';
import { createRoot, type Root } from 'react-dom/client';
import { BaseSinglePageApplication } from '@microsoft/sp-single-page-application-base';
import * as strings from 'SimpleSinglePageApplicationStrings';
import Simple from './components/Simple';

export default class SimpleSinglePageApplication extends BaseSinglePageApplication {
  private _root: Root | undefined;

  public override render(): void {
    this._root ??= createRoot(this.context.domElement);
    this._root.render(React.createElement(Simple, {
      userDisplayName: this.context.pageContext.user.displayName,
      siteTitle: this.context.pageContext.web.title,
      siteUrl: this.context.pageContext.web.absoluteUrl,
      environmentMessage: this.context.isServedFromLocalhost
        ? strings.AppLocalEnvironmentSharePoint
        : strings.AppSharePointEnvironment
    }));
  }

  protected override onDispose(): void {
    this._root?.unmount();
    this._root = undefined;
  }
}
```

The app creates a React root once in the DOM element that SharePoint provides. Subsequent renders reuse that root. When SharePoint disposes of the app, `unmount()` releases the React view.

## 6. Test the app in SharePoint with local scripts

From the project folder, trust the local HTTPS development certificate if you haven't already done so on this computer. Start the development server:

```console
npx heft trust-dev-cert
npm start
```

1. Wait for the build to finish. Keep the terminal running. If the browser doesn't open the debug page, use the following URL after replacing the site address and component ID.
1. If the browser asks for access to your local network, allow the trusted SharePoint site to reach your development server. If SharePoint prompts you to load debug scripts, verify the source is your local server before you select **Load debug scripts**.
1. Verify that the greeting uses your display name, the message mentions the local environment, and the link points to your test site. Change the greeting in `Simple.tsx`, save, and refresh after the rebuild to confirm that you're loading your local code.

```text
https://contoso.sharepoint.com/sites/spatest/_layouts/15/PortableComponent.aspx?componentType=SinglePageApplication&componentId=8a0cef95-00ce-413d-a6e5-8171bc230e20&debugManifestsFile=https%3A%2F%2Flocalhost%3A4321%2Ftemp%2Fbuild%2Fmanifests.js&debug=true&noredir=true
```

`debugManifestsFile` is the URL-encoded form of `https://localhost:4321/temp/build/manifests.js`. If the app doesn't load, open that address directly and confirm the browser trusts the certificate and returns JavaScript. If you changed the port, update both the server configuration and the encoded URL. If the manifest loads but the app doesn't, check the component ID and confirm that the server-side rollout is complete and the tenant has the SPA preview enabled.

<!-- Image placeholder: SharePoint prompt to load debug scripts from the local development server. -->

## 7. Package and deploy the app

1. Undo any temporary greeting change. Stop the development server with **Ctrl+C**.
1. Build and package the SPFx solution for production:

   ```console
   npx heft build --production
   npx heft package-solution --production
   ```

   Check that `sharepoint/solution/simple.sppkg` exists. The output name comes from `paths.zippedPackage` in `config/package-solution.json`.

1. In the SharePoint admin center, open **More features** > **Apps** > **Open**. On the **Manage apps** page, upload `simple.sppkg` to the tenant app catalog.
1. Review the package details. For a site-specific test, leave **Enable this app and add it to all sites** unselected and select **Enable app**. If your organization uses tenant-wide deployment and your administrator enables the app for all sites, skip the site installation step.
1. For a site-specific deployment, open the existing test site. Select **Settings** > **Add an app** > **From my organization**. Find the solution by its name in `config/package-solution.json`, select **Add**, and wait for installation to finish in **Site contents**.

<!-- Image placeholder: Manage apps with simple.sppkg selected and the site-specific deployment option shown. -->

## 8. Verify the deployed app without debug scripts

Leave the local server stopped. Open a new private browser window, sign in to the same tenant, and open the `initialPage` URL from step 2. Keep `componentType` and `componentId`. Remove `debugManifestsFile`, `debug`, and `noredir`.

```text
https://contoso.sharepoint.com/sites/spatest/_layouts/15/PortableComponent.aspx?componentType=SinglePageApplication&componentId=8a0cef95-00ce-413d-a6e5-8171bc230e20
```

Confirm that the app:

- Displays **The app is running on SharePoint as a single-page app** instead of the local environment message.
- Shows the signed-in user and the same site title and URL as before.
- Loads without a debug prompt or requests to `localhost:4321` in the browser's **Network** tab.

If SharePoint can't find the app, verify that the package is enabled, available on this site, and contains the component whose ID you copied. You don't need to create a page or add a web part. Share the nondebug URL with users who have access to the site.

<!-- Image placeholder: Deployed Simple app with the SharePoint environment message and the URL without debug parameters. -->

## Next steps

- [Explore single-page application scenarios](overview.md)
- [Connect to Microsoft Graph and Microsoft Entra secured APIs](../use-aadhttpclient.md)
