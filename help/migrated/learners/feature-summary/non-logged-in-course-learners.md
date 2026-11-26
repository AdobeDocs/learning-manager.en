---
title: Preview course modules without signing in
description: Find courses, learning paths, and certifications in the public catalog and preview available course modules in Adobe Learning Manager without signing in.
---
# Preview course modules without signing in

Adobe Learning Manager allows you to explore courses, learning paths and certifications and preview selected learning content without signing in. You can discover courses through search engines, AI assistants, or your organization's public catalog and review available content before creating an account.

You can browse learning object details, preview supported modules that are publicly accessible, and identify content that requires sign-in. To track your learning progress, complete courses, or earn certificates, you must sign in to Adobe Learning Manager.

This article explains how to find courses, learning paths and certifications in the public catalog and preview available course modules without signing in.

>[!NOTE]
>
>Learning activity completed without signing in is not tracked. Your progress and completions are not recorded, and certificates are not awarded.

## Find a course without signing in

The public catalog shows the courses, learning paths, and certifications that your organization has made available to visitors who are not signed in. You can browse and filter the catalog, and open the overview page of a course to see its details.

The address of a public catalog or course page contains `/nl/`. This indicates that you are viewing the page without signing in.

To find a course:

1. Do one of the following:

   1. Search for the course through a search engine or an AI assistant.
   1. Open the public catalog of your organization's academy.

   >[!NOTE]
   >
   >New or updated courses may take 15 to 20 minutes to appear in the public catalog.

1. Browse or filter the catalog to find the course that you want to explore.

1. Select the course.

   The **Course overview** page opens, displaying the course details and available module.

## Preview a course module

You can preview course modules that the course Author has made publicly available without signing in. On the course overview page, modules available for preview appear unlocked, while those that require sign-in appear with a lock icon. To access locked modules, sign in or register from the course overview page.

For learning paths and certifications, the availability of modules for preview depends on the public access settings of the individual courses.

When you preview a course module without signing in:

* Your learning progress and course completion are not recorded.
* Any progress made during the preview is not transferred to your learner account when you sign in.
* You cannot earn certificates or course credit.
* Notes and bookmarks are unavailable.

To preview a course module:

1. Open the **Course overview** page of the course.

1. Select an unlocked module.

   This opens a publicly available module. The module opens in a limited player, where you can view supported content, such as videos, PDFs, and SCORM modules, without signing in.

   ![Course module open in the limited player](assets/locked-unlocked-course.png)

## Frequently asked questions

### Why is not a course appearing on the public site?

The Administrator must verify the Public Catalog configuration in **Admin Settings** > **Public Catalog**. For a course to appear on the public site, it must belong to a catalog that the Administrator has selected for public access.

* **New accounts**: No catalogs are selected for public access by default. The Administrator must manually select the required catalogs.
* **Existing accounts**: For accounts that previously used the non-logged-in experience, the previously enabled catalogs are preselected.

### Why cannot an anonymous visitor play a module?

Making a catalog publicly accessible does not automatically make its course modules available for public consumption.

Ensure that the following conditions are met:

* Administrator has enabled public content playback in the Public Catalog settings.
* Author has enabled the module for public consumption.
* The module is an eligible self-paced module.

Classroom, virtual classroom, pre-work, and test-out content are not supported for anonymous consumption.

### Why does a module display a lock icon?

A lock icon indicates that the module is not available for public consumption. Anonymous visitors must sign in to access the restricted content. If the module is intended for public consumption, the Author must verify that:

* The module is eligible for public consumption.
* The module is enabled for public consumption.

### Why cannot an Author see the public consumption option?

The public consumption controls are available to Authors only after the Administrator enables public content playback in the Public Catalog settings. The Administrator must verify that public content playback is enabled in **Admin Settings** > **Public Catalog**.

### Why cannot an Author add or edit search metadata?

The options to edit the meta title and meta description become available only after the learning object is published. Author must publish the learning object before adding or editing its search metadata.