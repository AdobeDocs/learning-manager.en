---
title: Manage search metadata for learning objects
description: Edit meta titles and meta descriptions to control how courses, learning paths, and certifications appear in search engines and AI assistants in Adobe Learning Manager.
---
<!--
# Create a course for non-logged-in Learners

Adobe Learning Manager allows Authors to make selected self-paced modules available to visitors without requiring them to sign in. This helps prospective learners preview course content before creating an account and allows organizations to make learning content accessible to a wider audience.

As an Author, you can control which supported course modules are publicly consumable, restrict public access when needed, and manage metadata for courses, learning paths and certifications to improve discoverability through search engines and AI assistants.
-->

# Manage search metadata for learning objects

Adobe Learning Manager allows Authors to manage metadata for courses, learning paths, and certifications to improve their discoverability through search engines and AI assistants. This helps prospective learners discover relevant learning opportunities.

As an Author, you can manage meta titles and meta descriptions for learning objects to control how their information appears in search results.

>[!NOTE]
> 
> Learning objects are publicly discoverable only when an Administrator activates Public Catalog and makes their associated catalogs public. Custom metadata editing requires Administrator configuration. Search and AI discovery is available only for accounts with a custom domain.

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

### Frequently asked questions

<!--
+++ Why cannot an Author see the public consumption option?

The public consumption controls are available to Authors only after the Administrator enables public content playback in the Public Catalog settings. The Administrator must verify that public content playback is enabled in **Admin Settings** > **Public Catalog**.

+++
-->

+++ Why cannot an Author add or edit search metadata?

The options to edit the meta title and meta description become available only after the learning object is published. Author must publish the learning object before adding or editing its search metadata.

+++