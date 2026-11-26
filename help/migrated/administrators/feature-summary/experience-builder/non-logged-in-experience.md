---
description: Explains how Experience Builder can publish public-facing learning pages and catalogs for anonymous visitors, including key capabilities, supported widgets, prerequisites (Training Data Access Connector), limitations, and guidance for configuration, scalability, and migration from the legacy non-logged-in homepage.
jcr-language: en_us
title: Configure and manage non‑logged‑in pages in Experience Builder
exl-id: e4685cab-08ca-4b6b-93f4-a9eecf382dc4
---

# Non-logged-in learning in Adobe Learning Manager

The non-logged-in experience in Adobe Learning Manager allows organizations to make their learning content and portal pages accessible to visitors without requiring them to sign in. This helps organizations reach external audiences, promote training programs, and provide prospective learners, customers, and partners with access to publicly available learning resources.

Using Experience Builder, administrators can create and customize public-facing pages through a drag-and-drop interface. They can showcase courses, learning paths, categories, and promotional content using supported widgets. Branding and localization options help organizations tailor the learning experience to their brand identity and audience requirements.

Visitors can browse public catalogs, search and filter learning content, and view overview pages for courses, learning paths, and certifications. When administrators enable content playback, visitors can also play eligible self-paced learning modules that authors have marked for public consumption. Enrollment and personalized learning features continue to require visitors to sign in.

Experience Builder adapts page content and widget visibility based on the visitor's sign-in status. Administrators can configure and preview the signed-in and non-logged-in experiences before publishing their pages.

The Public Catalog page under Settings allows administrators to select which catalogs are publicly accessible, control content playback, and manage how search engines and AI assistants discover public learning pages. Administrators can also configure page metadata and set up data delivery for custom or headless learning experiences.

Public Catalog replaces the Training Data Access (TDA) connector previously available in Integration Admin. For existing customers, configurations are preserved, and previously enabled catalogs are automatically selected in the Public Catalog settings.

## Real-world use cases of non-logged-in experience

- **Marketing and outreach**: Organizations can promote their training programs to external audiences, such as prospective customers, partners, or job applicants, by making course catalogs and program details publicly accessible.
- **Corporate training portals**: Companies can provide a public-facing portal for compliance or onboarding information, allowing new hires or contractors to see what training is available before they receive credentials.
- **Event or campaign landing pages**: Organizations running learning campaigns or events can create dedicated public pages to highlight featured courses, schedules, or resources, increasing visibility and engagement.
- **Public learning**: Allow visitors to access eligible learning content without creating an account or signing in.
- **Search and AI discoverability**: Make public learning pages discoverable by supported search engines and AI assistants.

## Key concepts of non-logged in experience

Experience Builder's non-logged-in experience lets you publicly showcase learning content and portal pages, allowing visitors to browse without logging in.

- **Configure Public Catalog:** Activate Public Catalog from **Settings > Public Catalog** and select the catalogs you want to make publicly accessible. Public Catalog replaces the Training Data Access (TDA) connector previously available in Integration Admin.
- **Customize public-facing pages:** Create pages and menus using Experience Builder, add supported widgets, configure branding and localization, and preview both signed-in and non-logged-in experiences. Widget visibility adapts based on the visitor's sign-in status.
- **Enable learning content discovery:** Allow visitors to browse public catalogs, search and filter learning content, and view overview pages for courses, learning paths, and certifications without signing in.
- **Enable content playback:** Allow visitors to play eligible self-paced learning modules that authors have marked for public consumption. Enrollment and personalized learning features continue to require authentication.
- **Configure search and AI discoverability:** Control how search engines and AI assistants discover public learning pages. Configure default and individual learning object metadata to support discoverability.
- **Configure data delivery and monitor usage:** Manage allow-listed domains and service endpoints for custom or headless learning experiences. Use Public Catalog reports to monitor anonymous content consumption and monthly active visitors.

## Prerequisites for non-logged in experience

Before configuring the non-logged-in experience in Adobe Learning Manager, ensure the following:

- You have Administrator access to Adobe Learning Manager.
- Public Catalog is activated for your account.
- The catalogs you want to make accessible to non-logged-in visitors are configured as public catalogs.
- Your Adobe Learning Manager account is configured with a custom domain if you want to enable public discoverability through search engines and AI assistants.

## What visitors can do without logging in

Depending on the Public Catalog configuration, visitors can:

- Browse public catalogs and filter available learning objects.
- Search for publicly available learning content.
- View overview pages for courses, learning paths, and certifications.
- Explore promotional content, banners, and supported widgets on public pages.
- Play eligible self-paced learning modules when content playback is enabled and the modules are marked for public consumption by the author.
- Visitors must sign in to enroll in learning objects or access features that require an authenticated user.

## What's not available without logging in

On a non-logged-in Experience Builder site, visitors cannot access features or content that require user authentication. They are unable to enroll in trainings, start or consume courses, or access personalized widgets such as My Learning, Calendar, Compliance, Leaderboard, or Social Learning. These widgets depend on user-specific data and are only available after logging in.

Visitors also cannot perform actions like enrolling in a course or accessing any content that requires tracking progress or user context. Attempting to enroll or start a training prompts the visitor to log in or sign up before proceeding.

## Supported widgets in non-logged-in mode

In non-logged-in mode, only widgets that do not require user-specific data are supported. These include:

- Categories widget, which displays available training categories.
- Courses and paths widget, which shows courses and learning paths from the public catalog.
- Content box, for adding static text, images, or promotional content.
- HTML widget, for embedding custom HTML content.
- Iframe widget, for displaying external sites, videos, or tools within the page.
- Widgets that require user context, such as My Learning, Calendar, Compliance, Leaderboard, and Social Learning, are not available in non-logged-in mode.

Widgets that require user context, such as My Learning, Calendar, Compliance, Leaderboard, and Social Learning, are not available in non-logged-in mode.

## Activate Public Catalog in Adobe Learning Manager {#activate-public-catalog}

The **Public Catalog** settings replace the TDA connector previously available in **Integration Admin**, which was required to make learning content accessible to non-logged-in visitors. You can now manage public access to learning content directly from **Settings** > **Public Catalog** without configuring a separate connector. The TDA connector is no longer available in **Integration Admin**.

For existing customers, configurations are preserved, and previously enabled catalogs are automatically selected in the **Public Catalog** settings.

Before activation, the **Public Catalog** page displays a banner with an **Activate Public Catalog** button. The settings below the banner remain unavailable until you activate Public Catalog. Once activated, you can configure catalog access, content playback, search and AI discoverability, overview page metadata, and data delivery.

To activate the **Public Catalog**:

1. Sign in to Adobe Learning Manager as an **Administrator**.

2. Select **Settings** from the left navigation pane.

   ![Administrator settings navigation](./assets/administrator-settings-navigation.png)

3. Select **Public Catalog**.

   The **Public Catalog** page opens.

   ![Public catalog settings page](./assets/public-catalog-settings-page.png)

4. Select **Activate Public Catalog**.

   The **Activate Public Catalog** pop-up window appears.

   > [!NOTE]
   > Activating Public Catalog for an account cannot be reversed.

   ![Activate public catalog confirmation](./assets/activate-public-catalog-confirmation.png)

5. Select **Proceed**.

   A confirmation message appears indicating that **Public Catalog** has been activated. You can now configure the **Public Catalog** settings.

   ![Public catalog activation success](./assets/public-catalog-activation-success.png)

The **Public Catalog** page also displays the **Training Data Access (TDA)** connector settings previously available in **Integration Admin**, including the allowed domains and service URLs under the **Data delivery** section. View [Data delivery](#update-training-data-access-integrations-for-public-catalog) for more information.

## Select catalogs for public access

Choose the catalogs that visitors can browse. Only learning objects in these catalogs appear publicly and are available to search engines and AI assistants.

To enable Catalog access:

1. Select **Edit Catalogs** from **Catalog access**.

   The **Select public Catalogs** dialog box appears.

   ![Select public catalogs dialog](./assets/select-public-catalogs-dialog.png)

2. Use the following options to select the catalogs you want to make public:

   | Option | Description |
   | --- | --- |
   | Search Catalogs | Search for a specific catalog by name. |
   | Make all Catalogs public | Make all existing catalogs public. Any catalogs added or enabled later are automatically made public. Selecting this option makes all catalogs public. |
   | Select All | Select all catalogs currently listed in the dialog box. |
   | Select individual catalogs | Select the checkboxes next to the catalogs you want to make public. <br> **Note**: For new accounts, all catalogs are deselected by default. For existing accounts, previously enabled catalogs are selected automatically. |

3. Select **Apply**.

   Learning objects from the selected catalogs appear on the public site.

   ![Public catalog selection summary](./assets/public-catalog-selection-summary.png)

4. Select **Save**.

## Configure public course discovery

Adobe Learning Manager can make your public course pages for courses, learning paths, and certifications discoverable by search engines and AI assistants. As an Administrator, you choose which crawlers can access your public pages and what titles and descriptions they shows.

### About public course discovery

Search engines and AI assistants use automated programs, called crawlers, to read web pages. Adobe Learning Manager lets you allow or block two groups of crawlers for the catalogs you made public. For each public course, Adobe Learning Manager generates a meta title from the course title, a meta description from the short description, and structured data.

When a crawler visits, Adobe Learning Manager serves a pre-rendered version of the page that includes the title, description, course details, and module list. Adobe Learning Manager also generates a sitemap and a robots.txt file for each academy, based on your settings. The sitemap lists only courses in your selected catalogs and uses readable URLs that include the course title.

Crawlers see only what a visitor can see without signing in. Allowing a crawler doesn't guarantee that a search engine or AI assistant indexes, ranks, or cites your pages. Search and AI discovery settings apply to academies hosted on Adobe infrastructure, and they require a custom domain. Headless academies manage rendering and crawling on their own front end and use the metadata that Adobe Learning Manager provides through the public API.

**Note:** When **Public discoverability** is enabled, AI crawlers can read course metadata such as the title, description, course ID, learning type, duration, skills, and completion information. Crawlers do not receive the module content.

To enable public discoverability:

1. Enable **Public discoverability**.

   The **Allowed crawlers** and **Default page metadata** options appear.

   > [!NOTE]
   > Public discoverability can only be enabled for accounts with a custom domain.

   ![Public discoverability settings](./assets/public-discoverability-settings.png)

2. Select one or both crawler types from the **Allowed crawlers**:

   1. **Search crawlers**: Allows the search engines such as Googlebot, Bingbot, and other search crawlers to discover public course pages.

   2. **AI crawlers**: Allows the AI assistants such as OAI-SearchBot, Claude-SearchBot, PerplexityBot, and others to discover and reference public courses.

   > [!NOTE]
   > Adobe Learning Manager updates the **robots.txt** file based on your crawler selection. When **Public discoverability** is disabled, public pages remain accessible through direct links, but crawlers governed by these settings cannot access them.

3. Enter the following in the **Default page metadata**:

   1. **Meta Title**: Enter the title that appears as the headline in search results. You can enter up to 60 characters.

   2. **Meta Description**: Enter the description that appears under the title in search results. You can enter up to 160 characters.

   > Adobe Learning Manager uses this metadata for catalog and search pages and as a fallback for learning objects without generated or author-specified metadata.

4. Select **Save**.

### Control metadata for individual learning objects

The **Overview page metadata** section allows you to configure metadata, such as meta titles and meta descriptions, for individual learning objects. By default, each learning object uses its auto-generated metadata. You can choose to have Adobe Learning Manager automatically generate metadata or allow Authors to provide metadata for each course, learning path, and certification.

To configure the Overview page metadata:

1. Enable **Per-learning-object metadata** to use individual metadata for courses, learning paths, and certifications. If disabled, all overview pages use the default page metadata.

   **Note:** Adobe Learning Manager automatically generates structured data (JSON-LD) regardless of the metadata setting. The metadata is available through public APIs for both Adobe-hosted and headless academies.

   ![Overview page metadata settings](./assets/overview-page-metadata-settings.png)

2. Select one of the following options:

   | **Option** | **Description** |
   |----|----|
   | **Auto generate for each learning object** | Learning manager writes the metadata for each Course, Learning Path, and Certification from its content. |
   | **Authors fill in for each learning object** | Authors write the meta title and meta description. |

   > [!NOTE]
   > Adobe Learning Manager automatically generates structured data (JSON-LD), regardless of whether the page metadata is generated automatically or entered manually by the Author. It adds the JSON-LD to the page's HTML head section to help search engines and other crawlers understand the content and structure of public learning pages.
   >
   > Authors can provide metadata, such as the meta title and description, when the Administrator enables the option, but they do not need to create JSON-LD manually.

3. Select **Save**.

   > [!NOTE]
   > Changes to the course title, course description, meta title, or meta description appear on the non-logged-in site in approximately 10 to 15 minutes.

## Update Training Data Access integrations for Public Catalog

The **Data delivery** section allows you to configure the service endpoints and allowed domains for delivering and searching public learning content through a custom or headless front-end.

If you previously used the Training Data Access (TDA) connector to deliver learning content through a headless site or a non-logged-in experience, Adobe Learning Manager now determines which catalogs to expose based on the **Public Catalog** settings. Verify your selected catalogs, allowed domains, and service endpoints to ensure your existing public learning experience continues to work.

### Verify catalogs for your integration

The **Data delivery** section provides the retrieval and search endpoints required to deliver and search public catalog content on a custom or headless front end. Adobe Learning Manager automatically generates these endpoints when you activate **Public Catalog**. Use the generated endpoints to configure your integration.

Complete these steps for each catalog that your public experience uses:

1. Enter the domains in **Allow listed domains** under **Endpoints**. **Allow listed domains** specifies the domains allowed to call the endpoints. This field is required for custom or headless front ends. Otherwise, it is optional.

   ![Data delivery endpoints settings](./assets/data-delivery-endpoints-settings.png)

2. Select **Copy** to copy the service URLs that you want to use:

   1. **Data retrieval service URL**: The CDN endpoint that delivers training content and assets to your front-end.

   2. **Search service URL**: An endpoint that powers search and filtering over your public catalog.

3. Select **Save**.

## Download Public Catalog reports {#download-catalog-reports}

**Public Catalog Reports** track visitors who play content in public catalogs. Browsing a catalog or viewing a learning object overview page does not count toward usage.

Adobe Learning Manager identifies each visitor using a unique visitor ID generated from browser signals. The ID remains consistent for the same browser on the same device but differs across browsers and devices. The ID cannot be decoded or linked to an individual user. If a visitor signs in or registers, Adobe Learning Manager counts them as a signed-in user rather than an anonymous visitor for that month.

To download a **Public Catalog** **Report**:

1. Select **Reports** from the left navigation pane.

2. Navigate to the **Public Catalog Reports** section.

   ![Public catalog reports section](./assets/public-catalog-reports-section.png)

3. Select one of the following reports:

   1. **Content consumption**: When generating **Content consumption** report, choose a valid date range and select **Generate**. This report provides details about the content accessed by visitors who are not signed in, including the visitor ID, access date and time, content type, and the specific course, module, Learning Path, Certification, video, or audio resource accessed.

      ![Content consumption report options](./assets/content-consumption-report-options.png)

   2. **Monthly active users**: Select the report to initiate the download. A confirmation message appears, indicating that the report request has been submitted successfully. Once the report is ready, it is automatically downloaded to your default download folder. The **Monthly active users** report includes unique users based on their fingerprints, counting repeated access within the same month as a single user.

   The report is downloaded in CSV format. Depending on the selected report type, the CSV file contains the following fields:

**Content consumption fields**

| **Field** | **Description** |
|----|----|
| Visitor ID | Unique anonymous identifier assigned to a visitor who accesses public learning content. |
| Date Accessed | Date and time when the visitor accessed the content. |
| Content Type | Types of content accessed, such as PDF or VIDEO. |
| Module ID | Identifier of the module accessed. |
| Course ID | Identifier of the course associated with the module. |
| Resource | URL or identifier of the content resource accessed. |
| Learning Reference | Reference to the associated learning object, when available. |

**Monthly active users fields**

| **Field** | **Description** |
|----|----|
| Month | Month and year for which usage is reported. |
| Unique Non-Logged In Users | Number of unique visitors who played content without signing in during the specified month. Multiple content accesses by the same visitor within a month are counted as one. |

### Understand when changes appear on the public site

Changes to learning objects, catalogs, and Public Catalog settings in Adobe Learning Manager may take some time to appear on the public site. The following table outlines the expected time for each change to take effect.

| **Action** | **How changes are processed** | **Time to appear** |
|----|----|----|
| Create, update, or delete a learning object | Synchronization runs every 15 minutes, followed by 1 to 5 minutes of processing. | 15 to 20 minutes |
| Add or remove a learning object from a catalog | Synchronization runs every 15 minutes, followed by 1 to 5 minutes of processing. | 15 to 20 minutes |
| Add or remove catalogs under **Settings** > **Public Catalog** > **Edit Catalogs** | Synchronization runs every 30 minutes, followed by 5 to 30 minutes of processing. Allow up to one day for changes to appear. | Up to 1 day |
| Enable or disable Public discoverability | Changes are applied once a day. | Up to 1 day |
| Enable or disable Content playback | Changes apply only to learning objects created after catalog mapping is complete. The learning object synchronization timeline applies where relevant. | Not applicable |

## Use Public Catalog content on AEM sites

Learn how to make learning objects and course modules available to anonymous visitors on Adobe Experience Manager (AEM) sites using the Public Catalog feature in Adobe Learning Manager.

Adobe Learning Manager extends Public Catalog functionality to supported AEM learning experiences. Anonymous visitors can discover learning objects associated with public catalogs and access eligible course modules that authors have enabled for public consumption.

### Public catalog visibility

AEM respects the Public Catalog configuration in Adobe Learning Manager. In support of AEM learning experiences:

- Only catalogs configured as public are available to anonymous visitors.
- Anonymous visitors can view only courses and learning paths associated with public catalogs.
- Learning objects that are not associated with a public catalog aren't displayed to visitors who haven't signed in.

Administrators can manage public catalog visibility by navigating to **Settings** > **Public Catalog** in Adobe Learning Manager.

### Access learning content on AEM sites

Anonymous visitors can browse public catalogs and view the details of associated learning objects without signing in to Adobe Learning Manager.

On the learning object page in AEM:

- Visitors can view learning object details and available modules without signing in.
- Visitors must sign in to launch modules and access learning content.

Organizations can make learning object information publicly available while restricting access to learning content to signed-in learners.

**Note:** Making a catalog public allows visitors to discover associated learning objects but doesn't grant access to the underlying learning content.

### Access modules using direct links

The AEM learning object page supports direct links to individual modules.

When a visitor navigates between modules, the module identifier in the URL updates to reflect the selected module. Visitors can use this URL to directly access a specific module within the supported public learning experience.

## Limitations

- Only learning objects associated with public catalogs are available to anonymous visitors in supported AEM learning experiences.
- A module must be eligible for public consumption and explicitly enabled by the author before anonymous visitors can launch it.
- Making a catalog public doesn't automatically make all modules within its courses available for public consumption.
- Changes to course slugs are not supported.
- SEO meta tag injection is not supported.

## Frequently asked questions

### Why are not changes to learning objects reflected immediately on the public site?

Changes to learning objects and their associated metadata may take some time to appear in the non-logged-in experience. The updates are reflected in approximately 10 to 15 minutes, compared to the previous daily export cycle.

If recent changes are not visible on the public site, Administrators and Authors must allow the synchronization process to complete before checking again.

>[!NOTE]
>
>The 10 to 15-minutes synchronization interval was observed during the feature demonstration. Refer to the published Adobe Learning Manager synchronization Service Level Agreement (SLA) for the supported production timeframe.

### Why cannot an Administrator enable crawler access?

Crawler access for public discoverability requires the Adobe Learning Manager account to use a custom domain. Administrator must verify that a custom domain is configured for the account before enabling crawler access.
