---
title: Create a course for visitors who are not signed in
description: Make self-paced course modules publicly consumable, restrict public access, and edit search and AI metadata for learning objects in Adobe Learning Manager.
---
<!-- # Create a course for non-logged-in Learners

Adobe Learning Manager allows Authors to make selected self-paced modules available to visitors without requiring them to sign in. This helps prospective learners preview course content before creating an account and allows organizations to make learning content accessible to a wider audience.

As an Author, you can control which supported course modules are publicly consumable, restrict public access when needed, and manage metadata for courses, learning paths and certifications to improve discoverability through search engines and AI assistants. -->

# Manage search metadata for learning objects

Adobe Learning Manager allows Authors to manage metadata for courses, learning paths, and certifications to improve their discoverability through search engines and AI assistants. This helps prospective learners discover relevant learning opportunities.

As an Author, you can manage meta titles and meta descriptions for learning objects to control how their information appears in search results.

>[!NOTE]
> 
> Learning objects are publicly discoverable only when an Administrator activates Public Catalog and makes their associated catalogs public. Custom metadata editing requires Administrator configuration. Search and AI discovery is available only for accounts with a custom domain.

## Make course modules available without signing in

You can allow Learners to preview selected self-paced core modules without signing in to Adobe Learning Manager. Modules that you don't mark as publicly consumable stay available only to signed-in learners. You can mark only self-paced modules as publicly consumable. Module types that don't support public consumption are shown as **Not applicable**.

Visitors who play content without signing in can't use notes or bookmarks. They also can't track progress, earn completions, or receive certificates. For learning paths and certifications, public access follows the settings of each course they contain.

To mark modules as publicly consumable:

1. Sign in to Adobe Learning Manager as an **Author**.

2. Select **Add**.

   The Course Overview page opens.

3. Add the required details to create a course. View [Create a course](https://experienceleague.adobe.com/en/docs/learning-manager/using/authors/courses) for more information.

4. Select **Enable Public consumption** in the **Modules** section.

   This allows visitors to access selected course modules without signing in.

   ![Enable public consumption course modules](./assets/enable-public-consumption-course-modules.png)

5. Select **Add Modules** in **Content** to add the core modules that make up the course.

   >[!NOTE]
   > 
   > Public consumption applies only to **Content Modules**. Pre-work modules, test-out modules, Virtual Classroom and other non-self-paced modules, third-party licensed content, and acquired catalog content are not supported.

6. Make the self-paced modules available using one of the following options:

   | **Option** | **Description** |
   |----|----|
   | **Select all self-paced Modules** | Make all self-paced modules publicly playable. Other modules continue to require sign-in. |
   | **Publicly consumable** | Select this option for each self-paced module that you want to make publicly playable. |

7. Select **Save** > **Publish**. On the non-logged-in course overview page, the modules that you selected are unlocked. The modules that you did not select display a lock icon.

### Restrict public access to a module

You can restrict public access to a module at any time. Once restricted, visitors must sign in to access the module.

To restrict public access to a module:

1. Open the course that you want to edit.

2. Toggle off **Enable Public consumption** for the module.

3. Select **Save** > **Publish**.

   This restricts public access to the module, including when it is part of a learning path or certification.

## Edit search and AI metadata for learning objects

When the Administrator enables automatic metadata generation, Adobe Learning Manager automatically generates metadata for courses, learning paths and certifications including the meta title, meta description, and structured data. Search engines and AI assistants use this information to discover and display learning object details. They do not receive the module content.

The **Search & AI Metadata** page is available only for published courses, learning paths and certififcations when an Administrator enables **Authors fill in for each learning object** in the **Public Catalog** settings. If this option is not enabled, Adobe Learning Manager uses the automatically generated metadata.

Authors can provide a meta title and meta description for courses, learning paths, and certifications. The following are the default values:

- **Meta title**: Uses the learning object title.

- **Meta description**: Uses the learning object short description.

To customize the metadata for a published course:

1. Navigate to the **Course Catalog** page.

2. Open the course for which you want to edit the metadata.

   ![Course search metadata page](./assets/course-search-metadata-page.png)

3. Select **Search Metadata**.

   This opens the **Search metadata** page for the course with the following details:

   1. **Meta title**: Displays the learning object title.

   2. **Meta description**: Displays the learning object short description.

4. Select **Edit**.

   ![Edit course search metadata](./assets/edit-course-search-metadata.png)

5. Enter a **Meta Title** and **Meta description** for the course.

6. Select **Save**.

   Search engines and AI assistants use customized values instead of automatically generated values for the fields you edit. If you customize only the meta title or meta description, the other field retains its automatically generated value.

## When changes appear on the public site

Changes to courses and catalog associations in Adobe Learning Manager may take some time to appear on the public site. The following table shows the expected time for each change to take effect.

| **Action** | **How changes are processed** | **Time to appear** |
|----|----|----|
| Create, update, or delete a course | Synchronization runs every 15 minutes, followed by 1 to 5 minutes of processing. | 15 to 20 minutes |
| Add or remove a course from a catalog | Synchronization runs every 15 minutes, followed by 1 to 5 minutes of processing. | 15 to 20 minutes |
| Enable or disable Enable Public consumption for modules | Changes apply only to courses created after catalog mapping is complete. The course synchronization timeline applies where relevant. | Not applicable |

### Frequently asked questions

<!-- +++ Why cannot an Author see the public consumption option?

The public consumption controls are available to Authors only after the Administrator enables public content playback in the Public Catalog settings. The Administrator must verify that public content playback is enabled in **Admin Settings** > **Public Catalog**.

+++ -->

+++ Why cannot an Author add or edit search metadata?

The options to edit the meta title and meta description become available only after the learning object is published. Author must publish the learning object before adding or editing its search metadata.

+++