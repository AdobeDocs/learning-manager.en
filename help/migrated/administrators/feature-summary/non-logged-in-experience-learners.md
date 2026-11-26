---
title: Non-logged in experience for learners
description: Adobe Learning Manager native portal will support a non-logged way of accessing the training site. With this mode enabled, learners can discover and access the training site and check out various courses and content available. The non-logged in experience enables learners to browse courses without being logged in to a portal.
exl-id: 12260cca-d2d2-4e7c-991d-9b09690d4c0a
product_v2:
  - id: ed12e5b7-96e3-45e7-a17f-de222065ebcb
    internal-label: Learning Manager
---
# Non-logged in experience for learners

Adobe Learning Manager native portal will support a non-logged way of accessing the training site. With this mode enabled, learners can discover and access the training site and check out various courses and content available.

The non-logged in experience enables learners to browse courses without being logged in to a portal.

## Activate Public Catalog

To enable the non-logged in experience, the Administrator must activate Public Catalog in Adobe Learning Manager.

1. Log in to Adobe Learning Manager as an Administrator.
1. Select **[!UICONTROL Settings]** from the left navigation pane.
1. Select **[!UICONTROL Public Catalog]**.
1. Select **[!UICONTROL Activate Public Catalog]**.
1. Select **[!UICONTROL Proceed]** to confirm the activation.

>[!NOTE]
>
>Once activated, Public Catalog cannot be deactivated.

After activation, the Administrator can select the catalogs to make publicly accessible, enable content playback for eligible learning modules, and configure search and AI discoverability, overview page metadata, and data delivery settings.

For existing accounts that previously used the Training Data Access (TDA) connector, existing configurations are preserved, and previously enabled catalogs are automatically selected.

See Non-logged-in learning in Adobe Learning Manager for more information.

The Administrator can modify and configure the homepage, which is meant for non-logged in users.

>[!NOTE]
>
>This feature is not available in FedRAMP-authorized environments. See [Feature availability in FedRAMP environments](/help/migrated/feature-availability-in-fedramp-authorized-environment.md) for details.

## Learner APIs

Adobe Learning Manager - Learner APIs allow you to create a custom learning experience for your users. The usage of these APIs need a valid user token and are to be used only for the purpose of workflows where there is a fully licensed/registered Learner.
 
>[!IMPORTANT]
>
>They are not to be used, as is, for any sort of data retrieval to support any non-logged in user/shared users or any other such cases. For building a headless or AEM based non logged in experience, please contact us. We will suggest the right approach based on your requirement.
 
The non-logged in use cases require special handling. 

**Reach out to the Solution Architecture team, in case you have any questions on the appropriate use of these APIs and ensure that a Solution Architect has vetted a solution before you deploy it**.

## Launch the homepage options

On the Adobe Learning Manager homepage, select **Branding**. Then, on the left pane, select Non-logged in Homepage.

![homepage options](assets/non-logged-in-homepage.png)

*Select the option Non-logged in Homepage*

## Add a banner

Add a banner for any marketing announcement or feature the trending topic of the day. Select **Add banner**.

![banner](assets/add-banner-image.png)

*Add a banner*

Browse to the location of the image to be used as the banner. Then provide a link as an action button on the banner image. 

## Add categories

This component can be used to filter catalog by tags, skills, and catalog. This section contains a header and description for each category. Upon clicking, the user is redirected to the catalog page with the applied filters.  

Select **[!UICONTROL Add category]**. Then enter the details for the category. 

![add category](assets/add-category.png)

*Add the categories*

Save the category. The category is added to the section.

## Add a catalog

Add a catalog for non-logged in users so that they can browse all the training on the platform.

![add catalog](assets/add-catalog.png)

*Add a catalog*

All exported training will be present.

## Unsupported features

* Job aids will not be exported. However, learners can see them after logging in. 
* Sort By in the catalog component. 
* Default view setting used in admin app (Settings > General > List View). 
* Star rating/effectiveness. 
* Card icon setting. 
* Relevant skills and tags setting. 
* Learner app view that is shown catalog-wise. 
* Training overview pages - Clicking on the card redirects to Sign Up, after which a user is redirected to the training overview page / instance page.
* All enabled catalogs will be present. Any learner not having access to a catalog is unable to see the catalog and training in it after logging in.
* For the native option, changes to a course or learning path will only be reflected after 24 hours instead of in real time, while for the premium offering, they will be reflected after a minimum of 3 hours.
