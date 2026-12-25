---
title: Known issues for Adaptive Cards in the SharePoint app in Teams on mobile
description: Review known issues with rendering Adaptive Cards in the SharePoint app in Teams on mobile devices.
ms.date: 12/17/2026
ms.localizationpriority: high
---
# Known issues for Adaptive Cards in the SharePoint app in Teams on mobile

The following issues affect how Adaptive Cards appear in the SharePoint app in Teams on mobile devices.

1. When Image with Size value `small`, `medium` or `large` is used, it would render as square Image on mobile. A square image is recommended to be used so it maintains the aspect ratio on mobile, or other Size value “auto” might work.
1. When Image with Style value `person` is used, it's recommended that image is a square so it maintains the aspect ratio on mobile.
1. When `Input.ChoiceSet` is used, the first choice would appear to be selected on Mobile. It’s recommended to use a placeholder value as the first choice so that the user make right selection and do not end up submitting a blank value.
1. Format date-time functions, `formatDateTime`, `formatTicks`, `formatNumber` do not work on Android. The workaround is to use JavaScript methods in Adaptive Card itself or on server.
1. `RichTextBlock` is not yet supported.
