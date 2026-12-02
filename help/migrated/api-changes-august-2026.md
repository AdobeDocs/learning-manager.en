---
description: API changes in ALM
jcr-language: en_us
title: API changes in the August 2026 release of Adobe Learning Manager
product_v2:
  - id: ed12e5b7-96e3-45e7-a17f-de222065ebcb
    internal-label: Learning Manager
---

# API changes in the August 2026 release of Adobe Learning Manager

## User groups admin API in Adobe Learning Manager

This release adds three new Admin-scoped public API endpoints for managing custom user groups programmatically. You can create, rename, and delete custom user groups without using the Admin app, enabling you to automate group management as part of your identity or provisioning workflows.

These endpoints work only with custom user groups. System-managed groups, such as the All Users group and auto-generated user groups, have readOnly: true in the API response and cannot be modified or deleted through these endpoints.

For API authentication requirements, see [Adobe Learning Manager API authentication](https://experienceleague.adobe.com/en/docs/learning-manager/using/integration/developer-manual#authentication-using-oauth-20).

### User groups API endpoints

All three endpoints require an admin access token with write permissions (ROLE_ADMIN).

| **Method** | **Path** | **Operation** | **Success code** |
|---|---|---|---|
| POST | /primeapi/v2/userGroups | Create a custom user group | 201 Created |
| PUT | /primeapi/v2/userGroups/{id} | Update a group's name or description | 200 OK |
| DELETE | /primeapi/v2/userGroups/{id} | Delete a custom user group | 204 No Content |

### **Common request headers**

All three endpoints require the following headers.

```
Authorization: Bearer \<access-token\>
X-acap-user: \<user-id\>
X-acap-account: \<account-id\>
X-acap-caller-role: ROLE_ADMIN
Content-Type: application/vnd.api+json
Accept: application/vnd.api+json
```

### **Create a user group**

```
POST /primeapi/v2/userGroups
```

Creates a new custom user group with an initial list of members. The group is immediately available for use in the Admin app.

#### **Request body**

```
{
  "name": "Marketing Team",
  "description": "Custom user group for marketing onboarding",
  "data": [
    { "type": "user", "id": "11282373" },
    { "type": "user", "id": "11282374" }
  ]
}
```

#### **Request parameters**

| **Parameter** | **Required** | **Type** | **Description**                                                                     |
|---------------|--------------|----------|-------------------------------------------------------------------------------------|
| name          | Yes          | string   | Display name of the group. Must not be blank or whitespace-only.                    |
| description   | No           | string   | Optional description of the group's purpose.                                        |
| data          | Yes          | array    | Initial member list. Minimum 1 item, maximum 100 items.                             |
| data[].type   | Yes          | string   | Must be "user". No other resource types are accepted.                               |
| data[].id     | Yes          | string   | Numeric user ID string. The user must belong to the account and have ACTIVE status. |

>[!NOTE]
>
>The data array is only used at creation to set the initial member list. To add or remove members after creation, use the existing user group membership endpoints.

#### **Response 201 Created**

```
{
  "links": {
    "self": "https://<host>/primeapi/v2/userGroups"
  },
  "data": {
    "id": "2769204",
    "type": "userGroup",
    "attributes": {
      "dateCreated": "2026-06-04T14:19:53.000Z",
      "description": "Custom user group for marketing onboarding",
      "name": "Marketing Team",
      "readOnly": false,
      "userCount": 2
    }
  }
}
```

#### **Validation rules POST**

| **#** | **Validation**                                        | **Error code**                                           | **Trigger**                                    |
|-------|-------------------------------------------------------|----------------------------------------------------------|------------------------------------------------|
| 1     | name is present and not blank                         | USERGROUP_CREATE_NAME_REQUIRED                           | Name omitted or whitespace-only                |
| 2     | data contains at least 1 user                         | USERGROUP_CREATE_USERS_REQUIRED                          | data absent or empty array                     |
| 3     | data contains 100 or fewer users                      | USERGROUP_USERS_MAX_LIMIT_EXCEEDED                       | More than 100 entries in data[]                |
| 4     | All user IDs are numeric strings                      | INVALID_USER_IDS                                         | Non-numeric string found in data[].id          |
| 5     | All users exist in the account and have ACTIVE status | INVALID_USER_IDS / USERGROUP_CREATE_USERS_NOT_IN_ACCOUNT | User not found or not active                   |
| 6     | Account has not reached the custom group limit        | 400                                                      | Account-level limit for custom groups exceeded |

### **Update a user group**

```
PUT /primeapi/v2/userGroups/{id}
```

Updates the name and/or description of an existing custom user group. This endpoint cannot add or remove group members.

Either field may be omitted; omitting a field leaves its current value unchanged. Passing null for description clears it. Passing a blank string for name is rejected.

#### **Request body**

```json
{
  "name": "Updated Group Name",
  "description": "Updated description text"
}
```

#### **Request parameters**

| **Parameter** | **Required** | **Type** | **Description**                                                           |
|---------------|--------------|----------|---------------------------------------------------------------------------|
| name          | Yes          |  string   | New display name. Must not be blank if provided. Omit to leave unchanged. |
| description   | No           | string   | New description. Pass null to clear. Omit to leave unchanged.               |

#### **Response 200 OK**

```
{
  "data": {
    "type": "userGroup",
    "id": "2767870",
    "attributes": {
      "name": "Updated Group Name",
      "description": "Updated description text",
      "readOnly": false,
      "state": "Active",
      "userCount": 3
    }
  }
}
```

#### **Validation rules PUT**

| **#** | **Validation**                      | **Error code**                         | **Trigger**                                              |
|-------|-------------------------------------|----------------------------------------|----------------------------------------------------------|
| 1     | data is null or absent              | USERGROUP_UPDATE_USERS_NOT_ALLOWED     | Caller passed non-null data attempting membership change |
| 2     | name, if provided, is not blank     | USERGROUP_UPDATE_NAME_BLANK            | name sent as whitespace-only string                      |
| 3     | Group exists in this account        | INVALID_USER_GROUP_ID                  | Unknown {id} path parameter                              |
| 4     | Group is not already deleted        | DELETED_USERGROUP                      | Group was previously deleted                             |
| 5     | Group readOnly is false             | READ_ONLY_USERGROUP                    | System-managed group                                     |
| 6     | Group is a custom (non-system) type | USERGROUP_UPDATE_OPERATION_NOT_ALLOWED | System-internal group type                               |

### **Delete a user group**

```
DELETE /primeapi/v2/userGroups/{id}
```

Marks the specified custom user group as deleted. The group record is not permanently removed — its state is set to DELETED, which makes it invisible in the Admin app and ineligible for use in new configurations. The group ID cannot be reused.

#### **Request example**

```
DELETE /primeapi/v2/userGroups/2767870
Authorization: Bearer <access-token>
X-acap-user: <user-id>
X-acap-account: <account-id>
X-acap-caller-role: ROLE_ADMIN
```

#### **Response 204 No Content**

The response body is empty.

>[!NOTE]
>
>DELETE is not idempotent. Sending a second DELETE request to the same group ID returns a 400 error with the DELETED_USERGROUP code — not 204. Treat a 400 DELETED_USERGROUP response as confirmation that the group is already deleted. Bulk deletion is not supported; each group requires a separate DELETE request.

#### **Validation rules DELETE**

| **#** | **Validation**                      | **Error code**                         | **Trigger**                                       |
|-------|-------------------------------------|----------------------------------------|---------------------------------------------------|
| 1     | Group exists in this account        | INVALID_USER_GROUP_ID                  | Unknown {id} path parameter                       |
| 2     | Group is not already deleted        | DELETED_USERGROUP                      | Repeat DELETE on a group already in DELETED state |
| 3     | Group readOnly is false             | READ_ONLY_USERGROUP                    | System-managed group                              |
| 4     | Group is a custom (non-system) type | USERGROUP_UPDATE_OPERATION_NOT_ALLOWED | System-internal group type |

## External learning API in Adobe Learning Manager

This release adds five new Learner-scoped API endpoints for the External Learning feature. These endpoints allow learners to create, retrieve, and update external learning submissions programmatically, for example, from a mobile app, an integrated HR system, or a custom learning portal.

The external learning workflow through the API mirrors the workflow in the Learner app: a learner submits training details and an optional proof document, their direct manager receives a notification to review the submission, and on approval the record appears in the learner's transcript.

All five endpoints are learner-scoped. A learner can only access their own submissions — the API returns an error if a learner attempts to access another learner's data.

For API authentication requirements, see [Adobe Learning Manager API authentication](https://experienceleague.adobe.com/en/docs/learning-manager/using/integration/developer-manual#authentication-using-oauth-20).

### External Learning API endpoints

All endpoints require a learner access token (ROLE_LEARNER).

| **Method** | **Path**                              | **Operation**                    | **Success code** |
|------------|---------------------------------------|----------------------------------|------------------|
| GET        | /primeapi/v2/externalLearningSettings | Fetch account form configuration | 200 OK           |
| GET        | /primeapi/v2/externalLearnings        | List the caller's submissions    | 200 OK           |
| GET        | /primeapi/v2/externalLearnings/{id}   | Fetch a single submission        | 200 OK           |
| POST       | /primeapi/v2/externalLearnings        | Create a new submission          | 201 Created      |
| PUT        | /primeapi/v2/externalLearnings/{id}   | Update a pending submission      | 200 OK           |

### Common request headers

```
Authorization: Bearer <access-token>
X-acap-user: <user-id>
X-acap-account: <account-id>
X-acap-caller-role: ROLE_LEARNER
Accept: application/vnd.api+json
Content-Type: application/vnd.api+json (POST and PUT only)
```

### Submission status lifecycle

| **Status** | **Set by**       | **Meaning**                             | **Can learner update?**     |
|------------|------------------|-----------------------------------------|-----------------------------|
| PENDING    | System on create | Awaiting manager review                 | Yes- via PUT                |
| APPROVED   | Manager          | Accepted; appears in learner transcript | No- PUT returns 409         |
| REJECTED   | Manager          | Declined; review comment attached       | No- create a new submission |

APPROVED and REJECTED are terminal states. A rejected submission cannot be reopened; the learner must create a new submission.

### Fetch account form configuration

```
GET /primeapi/v2/externalLearningSettings
```

Returns the account-level form configuration. Call this endpoint before rendering a submission form. The response defines which fields to display, which are mandatory, their data types, and any custom fields configured by the administrator.

Check the top-level enabled attribute before proceeding, if false, the External Learning feature is not active for this account, and submission endpoints will return errors.

#### Response 200 OK

```
{
  "data": {
    "id": "8627",
    "type": "externalLearningSettings",
    "attributes": {
      "enabled": true,
      "updatedAt": "2026-06-05T06:51:20.000Z",
      "coreFields": [
        { "id": "title", "type": "TEXT", "mandatory": true, "editable": false, "order": 0 },
        { "id": "description_notes", "type": "TEXT", "mandatory": false, "editable": true, "order": 1 },
        { "id": "date", "type": "TIMESTAMP", "mandatory": false, "editable": true, "order": 2 },
        { "id": "score", "type": "NUMBER", "mandatory": true, "editable": true, "order": 3 },
        { "id": "duration", "type": "TEXT", "mandatory": false, "editable": true, "order": 4 },
        { "id": "attachments", "type": "FILE_UPLOAD", "mandatory": true, "editable": true, "order": 5 }
      ],
      "customFields": [
        {
          "id": "960369b2-...",
          "type": "NUMBER",
          "mandatory": true,
          "order": 0,
          "label": { "en_US": "Employee Code" }
        },
        {
          "id": "3c6cc6d9-...",
          "type": "DROPDOWN",
          "mandatory": true,
          "order": 1,
          "label": { "en_US": "Department" },
          "options": [
            { "option_id": "opt_1", "label": { "en_US": "IT" } },
            { "option_id": "opt_2", "label": { "en_US": "HR" } },
            { "option_id": "opt_3", "label": { "en_US": "FIN" } }
          ]
        }
      ]
    }
  }
}
```

#### Core field reference

| **Field ID**      | **Type**    | **Default mandatory** | **Notes**                                                                                                |
|-------------------|-------------|-----------------------|----------------------------------------------------------------------------------------------------------|
| title             | TEXT        | Yes                   | Training name. Always present. Cannot be disabled by the administrator.                                  |
| description_notes | TEXT        | No                    | Free-text description or notes.                                                                          |
| date              | TIMESTAMP   | No                    | Date range. Value shape: { "start_date": "<ISO-Z>", "end_date": "<ISO-Z>" }. Either value may be null.   |
| score             | NUMBER      | Yes                   | Value shape: { "achieved_score": <number>, "max_score": <number> }. Both values must be numeric.  max_score cannot be negative.       |
| duration          | OBJECT        | No                    | For example, { "timeSpan": 8, "period": "HOURS" }.                                                                 |
| attachments       | FILE_UPLOAD | Yes                   | Proof of completion. **Not** passed inside fields[] — use the top-level submissionUrl attribute instead. |

Custom fields are defined by the administrator and returned in customFields[]. Their IDs, types, mandatory flags, labels, and dropdown options vary by account configuration.

### List submissions

```
GET /primeapi/v2/externalLearnings
```

Returns a paginated list of the authenticated learner's own submissions, sorted by modifiedAt descending (most recently modified first).

#### **Query parameters**

| **Parameter** | **Default** | **Maximum** | **Description**                                                                                       |
|---------------|-------------|-------------|-------------------------------------------------------------------------------------------------------|
| page[offset]  | 0           | 5000        | Zero-based record offset.                                                                             |
| page[limit]   | 10          | 100         | Records per page. Values above 100 are silently clamped to 100.                                       |
| ls_qp_status  | —           | —           | Filter by status. Omit for all results. Valid values: PENDING, APPROVED, REJECTED (case-insensitive). |

#### **Response 200 OK**

```
{
  "links": {
    "next": "/primeapi/v2/externalLearnings?page[offset]=10&page[limit]=10"
  },
  "data": [
    { "id": "1001", "type": "externalLearning", "attributes": { "status": "PENDING", ... } },
    { "id": "1002", "type": "externalLearning", "attributes": { "status": "APPROVED", ... } }
  ]
}
```

### Fetch a submission

```
GET /primeapi/v2/externalLearnings/{id}
```

Returns the full record for a single submission belonging to the authenticated learner.

#### **Response 200 OK

```
{
  "data": {
    "id": "1001",
    "type": "externalLearning",
    "attributes": {
      "submissionUrl": "https://<cdn-url>/cert.pdf",
      "title": "Java Fundamentals Certification",
      "status": "PENDING",
      "creationSource": "LEARNER",
      "createdAt": "2026-04-14T08:30:00.000Z",
      "modifiedAt": "2026-04-16T11:45:00.000Z",
      "fields": [ "...resolved against live settings..." ]
    },
    "relationships": {
      "reviewerUser": { "data": null }
    }
  }
}
```

### Create a submission

```
POST /primeapi/v2/externalLearnings
```

Creates a new external learning submission in PENDING state. All mandatory fields defined in the account settings must be included. After a successful POST, the learner's manager receives an in-platform notification to review the submission.

### **File upload**

The attachments field is handled separately from the other fields. Do not include it inside fields[]. Instead:

1.Obtain a pre-signed S3 upload URL from the ALM file upload endpoint.

2.Upload the file to that URL.

3.Pass the resulting URL as the top-level submissionUrl attribute in your POST request.

#### **Request body**

```
{
  "data": {
    "type": "externalLearning",
    "attributes": {
      "submissionUrl": "<pre-signed-upload-url>",
      "fields": [
        { "id": "title", "type": "TEXT", "value": "Java Fundamentals Certification" },
        { "id": "description_notes", "type": "TEXT", "value": "Completed via online course platform." },
        { "id": "date", "type": "TIMESTAMP", "value": { "start_date": "2026-05-01T00:00:00.000Z", "end_date": "2026-05-15T00:00:00.000Z" } },
        { "id": "score", "type": "NUMBER", "value": { "achieved_score": 88, "max_score": 100 } },
        { "id": "duration", "type": "TEXT", "value": "40 hours" },
        { "id": "960369b2-...", "type": "NUMBER", "value": "1225" },
        { "id": "3c6cc6d9-...", "type": "DROPDOWN", "value": "opt_3" }
      ]
    }
  }
}
```

#### Field value shapes

| **Field type** | **Value shape**                                         | **Example**                                                    |
|----------------|---------------------------------------------------------|----------------------------------------------------------------|
| TEXT           | String                                                  | "Java Fundamentals"                                            |
| NUMBER         | Object with achieved_score and max_score                | { "achieved_score": 88, "max_score": 100 }                     |
| TIMESTAMP      | Object with start_date and end_date (ISO 8601, or null) | { "start_date": "2026-05-01T00:00:00.000Z", "end_date": null } |
| DROPDOWN       | option_id string from account settings                  | "opt_3"                                                        |
| FILE_UPLOAD    | Not allowed inside fields[] — use submissionUrl         | —                                                              |

#### Validation rules POST

| **#** | **Validation**                                                  | **Trigger**                                              |
|-------|-----------------------------------------------------------------|----------------------------------------------------------|
| 1     | External Learning is enabled for the account                    | Feature flag disabled                                    |
| 2     | All mandatory fields are present in fields[]                    | Mandatory field omitted                                  |
| 3     | Each field id, type, and value shape match the account settings | Wrong type or malformed value object                     |
| 4     | FILE_UPLOAD type not present inside fields[]                    | Attachment sent inside fields[] instead of submissionUrl |
| 5     | submissionUrl is a valid S3 pre-signed URL                      | CDN URLs and non-S3 URLs rejected at create time         |
| 6     | submissionUrl present when attachments.mandatory is true        | Attachments are required but submissionUrl is missing    |

### Update a submission

```
PUT /primeapi/v2/externalLearnings/{id}
```

Updates an existing PENDING submission. Only PENDING submissions can be updated. Attempting to PUT an APPROVED or REJECTED submission returns a 409 error.

**This endpoint uses full-replace semantics.** Provide the complete fields[] array in every PUT request, not just the fields you are changing. Fields omitted from the array are cleared.

#### Fields the learner can update

| **Field / attribute** | **Learner can update** | **Notes**                                                                  |
|-----------------------|------------------------|----------------------------------------------------------------------------|
| fields[]              | Yes                    | Full replace — include all fields, not just changed ones                   |
| submissionUrl         | Yes                    | CDN URLs are accepted on PUT; S3 pre-signed URLs are required only on POST |
| reviewerUserId        | No                     | Set by manager action; read-only to learner                                |
| reviewedAt            | No                     | Set by manager action; read-only to learner                                |
| reviewerComment       | No                     | Set by manager action; read-only to learner                                |
| status                | No                     | Controlled by manager: PENDING → APPROVED or REJECTED                      |
| creationSource        | No                     | Always LEARNER for API-created submissions                                 |
| createdAt             | No                     | Set at create time; immutable                                              |

#### Request body

```
{
  "data": {
    "type": "externalLearning",
    "attributes": {
      "submissionUrl": "<cdn-url>/cert-v2.pdf",
      "fields": [
        { "id": "title", "type": "TEXT", "value": "Java Fundamentals — Updated" },
        { "id": "description_notes", "type": "TEXT", "value": "Updated notes." },
        { "id": "date", "type": "TIMESTAMP", "value": { "start_date": null, "end_date": null } },
        { "id": "score", "type": "NUMBER", "value": { "achieved_score": 92, "max_score": 100 } },
        { "id": "duration", "type": "TEXT", "value": "42 hours" },
        { "id": "960369b2-...", "type": "NUMBER", "value": "1227" },
        { "id": "3c6cc6d9-...", "type": "DROPDOWN", "value": "opt_2" }
      ]
    }
  }
}
```

## API for learner-relevant certification ID and root certification ID in LT

When a recurring certification renews, Adobe Learning Manager creates a new version of the certification and automatically enrolls active learners into it. If your integration queries certification data directly rather than relying on the Adobe Learning Manager learner experience, you can use this API to determine exactly which version of a recurring certification is relevant to a specific learner at any point in time.

### Purpose of the API

Recurring certifications generate a new certification ID each time they renew. In the native Adobe Learning Manager learner experience, only the version relevant to each learner is shown. Older versions are hidden automatically once a learner moves to a newer one.

If your integration retrieves certification data independently, for example, to display certification information on an external portal, it may not automatically apply this filtering. Without it, a learner could see every historical version of a recurring certification, including those no longer relevant to them, with no indication of which to act on.

This API addressed that gap. Given the root certification ID, it returns the specific certification version that applies to a given learner, accounting for their enrollment history and any recurrences.

### Understand certification recurrence

When a certification is configured to recur, each renewal creates a new certification version with its own unique ID. All versions trace back to a single **root certification ID,** the ID of the original certification when it was first created.

For example, a certification that recurs every month might produce a sequence of versions over time, where each new version is generated automatically when the recurrence interval is reached. Learners who are actively enrolled when a recurrence occurs are automatically enrolled into the new version.

Because each version has a distinct ID, a learner's relevant version depends on their individual enrollment timeline:

- A learner who enrolled before a recurrence and completed their certification before the next recurrence occurred will have moved through several versions over time.

- A learner who enrolls partway through a recurrence cycle is enrolled directly into whichever version is current at the time they enroll.

### Determine the relevant certification version

Use the certification version API to identify which version of a recurring certification is relevant to a specific learner.

Provide the **root certification ID** as an input. The API evaluates the learner's enrollment history and returns the appropriate version based on the following rules:

| **Learner state**                                | **What the API returns**                                                                                                                     |
|--------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------|
| Learner is not yet enrolled in the certification | The latest available version of the certification                                                                                            |
| Learner is currently enrolled                    | The specific version the learner is currently enrolled in, accounting for any recurrences that have occurred since their original enrollment |

This means two learners querying the same root certification ID at the same time may receive different results, depending on each learner's individual enrollment history.

>[!NOTE]
>
>There may be a brief window during a recurrence, while the new version is being created, and enrollments are being migrated, in which the API may return the version that is about to be superseded rather than the newly created one.

**Example**

Consider a certification that recurs monthly, where four versions have been created over time because of successive recurrences:

- A learner who enrolled in the first version and progressed through each recurrence as it occurred will be returned to the version, they are currently active in, which reflects their own completion and recurrence history, not necessarily the very latest version that exists.

- A learner who has not yet enrolled at all will be returned to the most recently created version, since that is the version new enrollments should join.

This allows the integration to always direct a learner to the certification version that is relevant to them, rather than showing every historical version or guessing which one applies.

### API reference

**Get the applicable certification for a root certification**

```
GET /primeapi/v2/learningObjects/{loId}/applicableCertification
```

Resolves the certification version that applies to the current learner, given the ID of a root certification. For learners who are enrolled, this returns the version they are currently enrolled in. For learners who are not enrolled, this returns the latest active version.

| **Property**                                             | **Value**                |
|----------------------------------------------------------|--------------------------|
| **Scope**                                                | Learner read access      |
| **Rate limit (standard learner calls)**                  | 70 requests per minute   |
| **Rate limit (elevated or admin-level API credentials)** | 500 requests per hour    |
| **Response format**                                      | application/vnd.api+json |

>[!NOTE]
>
>This API returns version information for a single learner at a time. It does not return a list of all versions of a certification.

**Path parameters**

| **Parameter** | **Required** | **Type** | **Description**                                                                                                                                                           |
|---------------|--------------|----------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| loId          | Yes          | string   | The ID of the Learning Object, specifically, the root certification, for which the applicable version is being requested. This is subject to standard access permissions. |

**Query parameters**

| **Parameter** | **Required** | **Type** | **Description**                                                                                                                                                                                                                 |
|---------------|--------------|----------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| include       | No           | string   | A comma-separated list of related models to include in the response alongside the resolved certification, such as subLOs or enrollment. Uses the same include syntax as other Adobe Learning Manager learning object endpoints. |

**Example request**

```
GET /primeapi/v2/learningObjects/certification%3A167658/applicableCertification?include=subLOs
Accept: application/vnd.api+json
Authorization: oauth <access-token>
```

```
curl -X GET --header 'Accept: application/vnd.api+json' \
--header 'Authorization: oauth <access-token>' \
'https://<host>/primeapi/v2/learningObjects/certification%3A167658/applicableCertification?include=subLOs'
```

**Note**: The loId value must be URL-encoded. The colon in a certification ID such as certification:167658 is encoded as %3A.

**Example response 200 OK**

The response uses the same structure as a standard Learning Object response, returning the resolved certification.

>[!IMPORTANT]
>
>The id field in the response is the **resolved** certification's ID, the specific version applicable to this learner. It will commonly be different from the root certification ID you passed in as loId, since the whole purpose of this API is to translate a root ID into the correct current version.

```
{
  "data": {
    "id": "string",
    "type": "string",
    "attributes": {
      "authorNames": [
        "string"
      ],
      "bannerUrl": "string",
      "catalogs": [
        ...
      ]
    }
  }
}
```

**Response codes**

| **Status** | **Meaning**                                                                                                                                                                                                                                                                                                                                                   |
|------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 200        | The applicable certification was resolved successfully and is returned in response.                                                                                                                                                                                                                                                                           |
| 400        | The provided loId is either not a certification, or it is not a root certification. Pass the ID of the original certification, not a recurrence version, as the loId.                                                                                                                                                                                         |
| 401 / 403  | The request is missing valid learner credentials, or the credentials do not have the required access.                                                                                                                                                                                                                                                         |
| 404        | No active certification could be resolved for this root certification. For example, because every version in the chain has been retired or deleted, or because the certification has no recorded root certification reference at all. A 404 can also occur if a version is resolved successfully, but the calling learner does not have catalog access to it. |
| 500        | An unexpected server error occurred while resolving the certification. Retry the request; if the error persists, contact support.                                                                                                                                                                                                                             |

**Example error response**

```
{
  "meta": {
    "error": "string",
    "detail": "string"
  }
}
```

>[!NOTE]
>
>This API resolves the version for one learner per call. It does not return a list of every version that exists for a root certification.

**Important points**

* **Non-recurring certifications: I**f the loId you pass is a certification that is not configured to recur, the API returns that certification itself.
* **Skipped intermediate versions: I**f a learner's active enrollment moved directly from an earlier version to a later one without an active enrollment between, the API still resolves correctly to the learner's actual current version. The presence of intermediate versions that the learner did not actively engage with does not affect resolution.
* **Deleted versus retired certifications:** A certification version that has been deleted is excluded from resolution entirely. A retired certification may still be considered depending on its state; if you are relying on a specific version remaining resolvable, confirm its current state rather than assuming retirement alone removes it from consideration.
* **Resolution is deterministic:** If a learner's enrollment data is in an inconsistent state (for example, more than one enrollment is marked as current), the API resolves to the most recently created version rather than returning an unpredictable result or an error.

>[!NOTE]
>
>An administrator-scoped equivalent of this API is not currently available and is being evaluated for a future release.

### Use this API in your integration

A common use case is an external page or portal that lists certifications a learner can access. Rather than linking directly to a specific certification ID, which may become outdated after a recurrence. Link using the root certification ID and resolve the correct version at the moment the learner selects it.

* Store or reference certifications in your integration using the **root certification ID,** the ID of the certification as it was first created, before any recurrences.
* When a learner selects a certification to view or act on, call GET /primeapi/v2/learningObjects/{loId}/applicableCertification, passing the root certification ID as loId.
* Use the certification version returned in the response to direct the learner to the correct destination, whether that is an enrollment action or a view of their current progress.
* This ensures learners always land on the version of the certification that matches their actual enrollment and progress, even as the certification recurs over time and generates new versions.

## Reporting: Root Training ID in the Learner Transcript

The **Root Training ID** column is available by default in the Learner Transcript for all accounts.

| **Row type**                                                    | **Root Training ID value**                                                     |
|-----------------------------------------------------------------|--------------------------------------------------------------------------------|
| Certification configured to recur                               | The root certification ID that this version traces back to                     |
| Certification not configured to recur                           | The same value as the Training ID for that row                                 |
| A course embedded within a certification                        | The root certification ID of the parent certification, not the course's own ID |
| A course or learning path that is not part of any certification | The same value as the Training ID or Embedded Course ID for that row           |

>[!NOTE]
>
>For very large accounts with a high volume of certifications, Root Training ID values in the Learner Transcript are resolved in batches. This does not change the accuracy of the data, but very large transcripts may take longer to generate.

This column lets you group and report on a learner's complete history across every version of a recurring certification, rather than treating each recurrence as an unrelated, independent record. Each recurrence still appears as its own row in the Learner Transcript. The Root Training ID column simply identifies which rows belong to the same underlying certification.

>[!NOTE]
>
>Use the Root Training ID column when you need to trace a learner's full participation history across a recurring certification.

## Incremental User Report (job API) {#incremental-user-report}

### Overview

Adobe Learning Manager's Incremental User Report is a new Job API feature that lets administrators and integration developers export only the users whose data has changed within a specified date-and-time window. Instead of pulling the complete user list every time, you can request a targeted slice covering only new or modified users.

This document covers:

- Why incremental reporting exists and when to use it
- How the feature works – including the change-tracking model
- The new Job API for incremental user reports (payload, parameters, pagination)
- How to handle large accounts (5,00,000+ users)
- Tracked vs. non-tracked fields
- Limitations and non-goals

### Why use incremental reporting

This section explains the motivation for the feature and should help you decide whether incremental or full exports best fit your integration.

### The problem with full user exports

The current full user export (generateUsers job type) returns every user in an account with every execution. For large enterprise accounts this creates two significant problems:

| Customer | User Volume |
|----------|-------------|
| Customer A | 2.1 million users |
| Customer B | 7 million users |
| Customer C | 1 million+ users |
| Customer D | 7.7 million users (migration) |

* At these scales the export pipeline runs at approximately 90% CPU utilization while fetching, processing, and storing data.
* Downstream dashboards (PowerBI, Salesforce, custom integrations) re-ingest unchanged user records on every run, wasting bandwidth and processing time.
* There is no way to ask "which users changed since my last export?" using the current API.

### When to Use Incremental Reporting

Use the incremental export when you need to keep an external system synchronized with Adobe Learning Manager user data. Typical use cases:

* Keeping an enterprise dashboard (PowerBI, Tableau, SFDC) up to date with user profile changes.
* Feeding downstream identity management systems with role, state, or metadata changes.
* Running nightly or hourly delta-sync pipelines instead of full reloads.
* Reducing API load and data-transfer costs for accounts with millions of users.

Use the full export (generateUsers) when you need an authoritative baseline – for example, on first setup or after a long gap between syncs.

| Export Mode | Use when… |
|-------------|-----------|
| Full export (generateUsers) | Initial bootstrap; accounts with fewer than 50k users; recovery after a missed sync window. |
| Incremental export (generateUserIncrementalReport) | Regular delta-sync; large accounts; pipelines that need only changed records |

### Current Full User Report

(generateUsers) This section documents the existing Job API user report for reference. If you are already familiar with it, skip to the next section.

### How It Works

The current user CSV report is submitted as a job via the Jobs API. A Snaplogic pipeline picks up the task, executes a MySQL query against the CAPTIVATE database (user, usergroup, usergroup_user tables), and generates a CSV file.

### Available Filters

The payload supports three optional filters:

* `expandMetadata` – Pass true to export metadata as a separate column.
* `fetchActiveUsers` – Pass true to export only active users.
* `peerAccountId` – To generate the user report for a peer account.

### CSV Columns

The exported CSV contains the following columns:

```
internalUserID, userEmail, customerDefinedUniqueUserId, name, managerEmail,

userType, state, excludedFromGamification, pointsEarned, profile, roles,

dateCreated, lastLoginDate, dateDeleted, uiLocale, contentLocale,

timeZoneCode, userSource, group, AF_location, AF_login, AF_externalaf,

lastSocialActivityDate

```

### Request Payload

Job type: generateUsers. Admin role only.

```
{

  "data": {

    "type": "job",

    "attributes": {

      "description": "<description of your choice>",

      "jobType": "generateUsers",

      "payload": {

        "expandMetadata": "<true to export metadata as separate column>",

        "fetchActiveUsers": "<true to export ACTIVE users only>",

        "peerAccountId": "<peerAccountId for peer account report>"

      }

    }

  }

}
```

### Limitations

* No date-based filtering – every execution exports all users.
* Not feasible for large accounts – pipeline resource exhaustion above ~1 million users.
* No incremental or delta capability.

### Incremental User Report (generateUserIncrementalReport)

This section documents the newly introduced feature - Incremental User Report feature.

### What is an incremental export?

An incremental export returns only users whose tracked data has changed within a specified start and end date-time window. The backend stores a last-modified timestamp for each user's tracked fields. When you request a report for a given window, only users whose most recent change falls within that window are included.

### How the change-tracking model Works

Adobe Learning Manager maintains a last-modified timestamp that is updated whenever any tracked field for a user changes. 

When you request an incremental report with a start_date_time and end_date_time, the system returns users whose last-modified timestamp falls within [start_date_time, end_date_time]. If a user was modified both within and after the window (i.e., they were changed again after end_date_time), that user is not included in the report – because their last-modified timestamp is now beyond the window.

>[!NOTE]
>
>This means an incremental export captures users whose most recent change is in the specified window – not every user who was touched at any point during the window.

### Fields tracked for changes

A user is included in an incremental report if any of the following fields changed:

| Field | Notes |
|---|---|
| userEmail | Email address of the user |
| name | First name of the user |
| managerId | User table stores managerId. If the managerId changes, the field is flagged as changed. If only the manager's email changes (same managerId), this field is NOT considered changed. |
| type | Internal or external user classification |
| state | Active or deleted |
| profile | User profile assignment |
| roles | Role additions or deletions |
| uiLocale | User interface locale |
| contentLocale | Content locale |
| timeZoneCode | User time zone |
| Active Fields (AF_*) | All configured active fields, e.g. AF_location, AF_login |
| metadata | All configured metadata fields |

### Fields not tracked for changes

The following fields appear in the CSV output but do not trigger inclusion in an incremental export when they change:

* excludedFromGamification
* pointsEarned
* lastLoginDate
* dateDeleted
* dateCreated
* userSource
* lastSocialActivityDate

### Output format

The incremental CSV report has the same columns and format as the full user CSV report. All columns appear in the same order, including all active field and metadata columns – regardless of which fields changed for the exported users.

>[!NOTE]
>
>If a new active field is added or an existing one is removed, all users affected by that change will appear in the next incremental export. New columns from new active fields are appended at the end of the report so that existing integrations keyed on column position do not break.

### New job API for Incremental User Report

The incremental user report uses the Job API to generate a CSV file that contains users whose tracked data changed within the specified date-and-time window. For large result sets, use the same pagination model described later in this document: submit the same date window in each request and pass the last userId received in the previous response as fromUserId to retrieve the next chunk.

### Job type

Job type: generateUserIncrementalReport

### Request payload

```
{

    "data": {

        "type": "job",

        "attributes": {

            "description": "description of your choice",

            "jobType": "generateUserIncrementalReport",

            "payload":{

                 "fullExport": <Pass true to export all users. If fullExport is true, fromDate and toDate are ignored>,

                 "expandMetadata": <Pass true to export metadata as separate columns>,

                 "fromDate": <Start of the change window in ISO format, for example 2020-01-01T18:30:00.000Z>,

                 "toDate": <End of the change window in ISO format, for example 2020-01-31T18:30:00.000Z>,

                 "fromUserId": <For paginated requests, pass the last userId received in the previous response>

            }

        }

   }

}
```

### Payload parameters

| Parameter | Type | Description |
|---|---|---|
| fromDate | String (ISO 8601) | Required for incremental export. Start of the change window. Use ISO 8601 format. |
| toDate | String (ISO 8601) | Required for incremental export. End of the change window. Use ISO 8601 format. |
| fromUserId | String | Optional. For paginated requests, pass the last userId received in the previous response as fromUserId. Omit this parameter for the first request. |
| expandMetadata | Boolean | Optional. If true, exports metadata as separate columns. |

For incremental export, pass `fromDate` and `toDate` to define the change window. If the result set is larger than one chunk, continue pagination by sending the same `fromDate` and `toDate` and passing the last `userId` from the previous response as `fromUserId`. If fullExport is true, the date window is ignored and the API generates a full user export.

### Handling large accounts (500k+ Users)

User reports are generated using a data platform pipeline and output is returned in chunks to support large accounts. If an incremental export covers more than 500,000 users, the report is paginated.

### Pagination model

To retrieve all pages for a large incremental export, pass the same startDateTime and endDateTime in each request, and additionally pass the userId of the last user received in the previous chunk as fromUserId. The API will return the next set of up to 500,000 users with userId greater than the passed fromUserId.

### Pagination workflow

Step 1: Submit the first request without fromUserId.

```
// First request – no fromUserId

{

  "payload": {

    "startDateTime": "2026-05-01T00:00:00Z",

    "endDateTime": "2026-05-31T23:59:59Z"

  }

}
```

Step 2: Receive the first chunk (up to 500,000 users). Note the last userId in the response.

Step 3: Submit the next request, passing the same date window and the last userId from the previous response as fromUserId.

```
// Subsequent request – pass last userId from previous response as fromUserId

{

  "payload": {

    "startDateTime": "2026-05-01T00:00:00Z",

    "endDateTime": "2026-05-31T23:59:59Z",

    "fromUserId": "<last userId from previous response>"

  }

}
```

Step 4: Repeat until a response returns fewer than 500,000 records, indicating you have reached the last page.

| Request | fromUserId Parameter |
|---|---|
| First page | Omit fromUserId |
| Second page | Pass the last userId from the first page as fromUserId |
| Third page | Pass the last userId from the second page as fromUserId |
| … (continue) | … |
| Last page | Response contains fewer than 500,000 records |

>[!NOTE]
>
>Ensure your `startDateTime` and `endDateTime` remain identical across all paginated requests for a single export run. Changing the date window mid-pagination will produce inconsistent results.

### Limitations

The incremental user report is intentionally scoped. The following capabilities are out of scope:

* Not a user audit report – it does not list which specific fields changed.
* No old/new value comparison – the report shows current field values only.
* No per-change timestamps – the time of individual field modifications is not surfaced.
* No indication of the number of changes – a user modified once and a user modified ten times appear identically in the export.
* Existing report format is unchanged – the CSV column structure is the same as the full user report.

### Connector integration

The incremental user report is designed to be used in Adobe Learning Manager connectors (PowerBI, Salesforce, and others) as a drop-in replacement for the full user report in regular sync pipelines. This allows connectors that today use generateUsers to migrate to the incremental model without changes to the downstream data schema.

Connectors can use the incremental report for delta-sync and fall back to the full report for bootstrap or recovery.
