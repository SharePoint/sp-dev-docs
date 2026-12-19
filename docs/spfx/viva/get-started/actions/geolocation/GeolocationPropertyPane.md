---
title: Geolocation settings in Card Designer (retired)
description: Identify retired geolocation actions in existing SharePoint Framework Adaptive Card Extensions.
ms.date: 12/18/2026
ms.localizationpriority: high
---

# Geolocation settings in Card Designer (retired)

> [!WARNING]
> Geolocation actions in Adaptive Card Extensions [retired in SharePoint Online on December 1, 2026](../../../../release-1.23.0.md#deprecations). These examples are for identifying existing uses only. For new development, see [Build your first SharePoint Adaptive Card Extension](../../build-first-sharepoint-adaptive-card-extension.md).

In this tutorial we will see how we can use the card-designer card's property pane to explore geolocation actions.

We will:

- Update the card strings
- Introduce geolocation actions on the Card View, Primary button and Secondary button

Open a test SharePoint page, for example `https://contoso.sharepoint.com/sites/devsite/SitePages/Geolocation.aspx`, and load local manifests using the [SPFx developer toolbar](../../../../debug-modern-pages.md). Edit the page to add and configure the ACE.

Here, click on the '+' icon in the middle of the page, and add the `card-designer` card on the canvas.

Next, click the pencil icon adjacent to this card to open the property pane.

## Update the card strings

Here, first set the `card size` to `Large`.

To provide descriptive labels, change `Title` to `GeoLocation`, `Heading` to `GeoLocation Demo` and `description` to `Demo GeoLocation Actions`.

![Adding strings in the property pane of card designer card](../../../../../../docs/images/viva-extensibility/geolocation/geoloactionPropertyPaneStrings.png)

## Adding action on Card View

Under `Actions`, click the drop-down menu of `card action` and select `Select location from a map` option.

![Set the on-click action to "Select location from a map" from the drop-down menu of card-view](../../../../../../docs/images/viva-extensibility/geolocation/geoloactionPropertyPaneCardAction.png)

## Adding action on Primary button

Next, for the `Primary Button`, set the `Title` to `My Location` and from its action drop-down menu, select `Display a specified or current location`.

![Set the on-click action to "Display a specified or current location" from the drop-down menu for the primary button](../../../../../../docs/images/viva-extensibility/geolocation/geoloactionPropertyPanePrimaryButtonAction.png)

### Adding action on Secondary button

Finally, for the `Secondary Button`, set the `Title` to `Custom Location` and from its action drop-down menu, select `Display a specified or current location`.

Next, turn on the `Display a specified location` toggle button.

This will bring up two text boxes for location coordinates.

Here you may provide any location coordinates of your choice.

For our example, we are putting in `27.98884062493244` as the value for the text-box labeled `latitude` and `86.9249751` for the text-box labeled `longitude`. These are the coordinates of Mount Everest.

![Set the on-click action to "Display a specified or current location" from the drop-down menu for the secondary button and pass coordinates of your choice in the respective location text-boxes](../../../../../../docs/images/viva-extensibility/geolocation/geoloactionPropertyPaneSecondaryButtonAction.png)

## Try the geolocation actions

Now close the property pane and click `Preview` from the top right hand corner of the page:

- Click on the card itself to select a location from the map
- Clicking on `My location` will open a map showing your current location
- Clicking on `Show custom location` will open a map showing your custom location (Mount Everest)

You can now check out the three geolocation actions that you introduced via the property pane.

![Card-Designer card with geolocation actions configured](../../../../../../docs/images/viva-extensibility/geolocation/geoloactionPropertyPaneCardGenerated.png)

> [!NOTE]
> This property-pane experience doesn't allow you to introduce onAction callback, and hence the action `Select location from a map` is actually a no-op.

## See Also

- [Microsoft Learn: Create Adaptive Card Extensions for the SharePoint dashboard](/training/modules/sharepoint-spfx-adaptive-card-extension-card-types)
