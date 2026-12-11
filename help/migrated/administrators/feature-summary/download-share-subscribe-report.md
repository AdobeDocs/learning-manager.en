---
jcr-language: en_us
title: Download, share, and subscribe to a report using Report Builder
description: Generate, share with other administrators, and schedule delivery for reports in Adobe Learning Manager Report Builder.
contentowner: mmanuel
product_v2:
  - id: ed12e5b7-96e3-45e7-a17f-de222065ebcb
    internal-label: Learning Manager
---

# Download, share, and subscribe to a report

## Overview

Download reports, share reports with other administrators, and schedule report delivery to users in your Adobe Learning Manager account, regardless of their assigned roles.

After you save a report in Report Builder, you can download it on demand, share it with other administrators in your account, or schedule recurring email delivery to users and user groups in your Adobe Learning Manager account. Subscription recipients can receive and download reports regardless of their assigned roles.

## Download a report

1. In the **Reports** tab, locate the report you want to download.
2. Select **Download**.
3. Select **OK**.

    ![](assets/report-builder-0048.png)

    Report generation runs asynchronously. You'll receive an in-app notification when the file is ready.

4. Open the notification and download the file.

>[!NOTE]
>
>If your report has no matching data, for example, because filters return no results, an empty file is still generated. You won't receive an error; the downloaded file will have headers but no rows.

## Share and subscribe to a report in Report Builder

Share saved reports with other administrators and configure scheduled email delivery to users and user groups in Adobe Learning Manager.

The **Share & Subscribe** dialog has two independent capabilities:

* Share: Grant other administrators access to a saved report in Report Builder.
* Subscribe: Schedule report delivery to users in your Adobe Learning Manager account, regardless of their assigned roles.

You can configure sharing and subscriptions independently.

## Report sharing and subscription permissions

| Capability | Share | Subscribe |
|---|---|---|
| Purpose | Provide access to a saved report | Schedule report delivery |
| Eligible recipients | Administrators | Any user in the ALM account |
| User groups | Subject to administrator-only sharing restriction | All members receive the subscription email |
| Report access | Through Report Builder | Through the subscription email |
| Download | Through Report Builder | From the subscription email |
| Recurring delivery | No | Daily, weekly, or monthly |


## Share a report with other administrators

Shared admins can view, duplicate, and edit the report.

1. Open the report you want to share.
2. Select **Action** > **Share & Subscribe**.

    ![](assets/report-builder-0049.png)

3. Under **Admins with shared access**, select **Edit**. Then select **Select users / usergroups** field.
4. Search for and select the admins or user groups you want to share with.
5. Select **Save**.

>[!NOTE]
>
>Sharing and subscribing to reports are separate capabilities. Sharing a report is restricted to administrators. Users who receive a report through a subscription can access and download the report from the subscription email, but the subscription does not grant them shared access to the report in Report Builder. This prevents users from confusing email-based report access with Report Builder sharing permissions.


The selected admins can now access the report in their Report Builder view.

Create a report once and share it with all administrators who need the same data for their regular tasks. This avoids duplicate reports where different administrators independently build variations of the same report, making it harder to maintain consistency and track the authoritative version. When you share a report, recipients can view, duplicate, and edit it, so one well-configured report can serve as the foundation for any team-specific variations.

>[!NOTE]
>
>Admins with shared access can view, duplicate, and edit the report. To remove access, return to **Share & Subscribe** and deselect the user or user group.

## Subscribe users to a report

Configure recurring email delivery of a report to users or user groups in your Adobe Learning Manager account. Subscription recipients can receive and download reports regardless of their assigned roles.

1. Open the report you want to subscribe admins to.
2. Select **Actions**  **Share & Subscribe**.
3. Under **Admins with subscription**, select Edit.
4. Select the **Email frequency** dropdown.
5. Choose a frequency:

    * **Send daily**

    * **Send weekly**

    * **Send monthly**

6. In the **Select users / usergroups** field, search for and select the admins or user groups to subscribe.
7. Select **Save**.

Recipients receive the report subscription email according to the selected frequency.

>[!TIP]
>
>Apply at least one sort to the report before setting up a subscription. This ensures row order is consistent across every scheduled delivery.

>[!NOTE]
>
>Report subscriptions are not restricted to administrators.


* Any user belonging to the Adobe Learning Manager account can receive a subscription email, regardless of their assigned role.
* When you select a user group, all members of that group receive the subscription email.
* Subscription recipients can access and download the report from the email.
* Receiving a subscription email does not grant the recipient administrator access to Report Builder.
