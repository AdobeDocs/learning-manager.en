---
description: Learn how to use the board subscription settings and subscribers APIs to configure digest emails and manage board subscribers
jcr-language: en_us
title: API changes in Nov 2026
exl-id: 9b2d3856-810c-4352-bf18-667f698d4d70
---

# API changes in December 2026

## APIs for discussion board instructor notifications {#api-discussion-board-instructors}

This article describes the new APIs that support discussion board instructor notifications. Use them to subscribe instructors and cohort managers to discussion boards and to control which activity appears in their digest emails.

### API sequence {#api-sequence}

The APIs fall into two groups. The `boardSubscriptionSettings` API works at the account level. The subscribers API works at the board level. Use the APIs in this sequence:

|Step|API|Purpose|Scope|
|---|---|---|---|
|1|[`POST /boardSubscriptionSettings`](#api-create-settings)|Set the account-level settings.|`admin:write`|
|2|[`PATCH /boardSubscriptionSettings`](#api-update-settings)|Update the account-level settings.|`admin:write`|
|3|[`GET /boardSubscriptionSettings`](#api-get-settings)|Retrieve the account-level settings.|`admin:read`|
|4|[`GET /boards/{id}/subscribers`](#api-get-subscribers)|Get the list of users subscribed to a board.|`admin:read`|
|5|[`POST /boards/{id}/subscribers`](#api-subscribe-users)|Subscribe users to a board.|`admin:write`|
|6|[`DELETE /boards/{id}/subscribers/{userId}`](#api-unsubscribe-user)|Unsubscribe a user from a board.|`admin:write`|

### Authentication and permissions

Anyone who authenticates with OAuth and has the `admin:read` and `admin:write` scopes can call these APIs. The APIs use the following OAuth scopes:

* `admin:read`: List subscribers and read notification settings (`GET` requests).
* `admin:write`: Create or change notification settings, and add or remove subscribers (`POST`, `PATCH`, and `DELETE` requests).

>[!NOTE]
>
>Board access is checked again when a notification is sent. If a subscriber loses access to a board, delivery is skipped for that board, but the subscription is kept. Delivery resumes if access returns.

### Limits and considerations

* The number of subscribers that can be added is capped.
* The digest is sent as a single email with no pagination, and the email body has a size limit. For boards with heavy activity, choose a digest frequency that keeps each email manageable, such as every 6 hours.
* Digest links open the post, comment, or reply only for users who are logged in.

## API to create account-level settings {#api-create-settings}

### Purpose of the API {#purpose-create-settings}

Use this API to set the account-level settings for board subscription notifications for the first time. The settings control how notification digests are generated across the account:

* Which discussion board events generate notifications.
* How often digest emails are sent.
* Whether posts, comments, replies, and votes are included.

To change the settings afterward, use [`PATCH /boardSubscriptionSettings`](#api-update-settings).

### Endpoint {#endpoint-create-settings}

```http
POST /primeapi/v2/boardSubscriptionSettings
```

|Property|Value|
|---|---|
|Scope|`admin:write`|
|Request format|`application/vnd.api+json;charset=UTF-8`|
|Response format|`application/vnd.api+json;charset=UTF-8`|

### Request body {#request-body-create-settings}

Send the settings as attributes of a `boardSubscriptionSettings` resource.

|Field|Type|Description|
|---|---|---|
|`notifyNewPost`|boolean|Whether subscribers are notified when a new post is added to a board.|
|`notifyComment`|boolean|Whether subscribers are notified when a comment is added to a post.|
|`notifyReply`|boolean|Whether subscribers are notified when a reply is added to a comment.|
|`digestFrequencyHours`|integer|How often, in hours, the digest email is sent. Valid values range from 1 to 168 (one week). For example, 24 sends a daily digest and 168 sends a weekly digest.|

### Example request {#example-request-create-settings}

```bash
curl -X POST \
--header 'Content-Type: application/vnd.api+json;charset=UTF-8' \
--header 'Accept: application/vnd.api+json' \
--header 'Authorization: oauth <access-token>' \
-d '{
  "data": {
    "type": "boardSubscriptionSettings",
    "attributes": {
      "notifyNewPost": true,
      "notifyComment": true,
      "notifyReply": true,
      "digestFrequencyHours": 24
    }
  }
}' \
'https://learningmanager.adobe.com/primeapi/v2/boardSubscriptionSettings'
```

### Example response - 201 Created {#example-response-create-settings}

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/boardSubscriptionSettings"
  },
  "data": {
    "id": "1010",
    "type": "boardSubscriptionSettings",
    "attributes": {
      "digestFrequencyHours": 24,
      "notifyComment": true,
      "notifyNewPost": true,
      "notifyReply": true
    }
  }
}
```

### Response codes {#response-codes-create-settings}

|Status|Meaning|
|---|---|
|201|The request succeeded. The account-level settings were created.|
|400|A generic bad request error.|
|401|The request is missing valid credentials, or access was denied due to invalid credentials.|

## API to update account-level settings {#api-update-settings}

### Purpose of the API {#purpose-update-settings}

Use this API to update the account-level settings that you created with [`POST /boardSubscriptionSettings`](#api-create-settings). For example, change the digest frequency or turn an event type on or off.

### Endpoint {#endpoint-update-settings}

```http
PATCH /primeapi/v2/boardSubscriptionSettings
```

|Property|Value|
|---|---|
|Scope|`admin:write`|
|Request format|`application/vnd.api+json;charset=UTF-8`|
|Response format|`application/vnd.api+json;charset=UTF-8`|

### Request body {#request-body-update-settings}

Send the attributes that you want to change, in the same format as the create API: `notifyNewPost`, `notifyComment`, `notifyReply`, and `digestFrequencyHours`. Attributes that you don't send keep their current values. For the description of each attribute, see [API to create account-level settings](#api-create-settings).

### Example request {#example-request-update-settings}

```bash
curl -X PATCH \
--header 'Content-Type: application/vnd.api+json;charset=UTF-8' \
--header 'Accept: application/vnd.api+json' \
--header 'Authorization: oauth <access-token>' \
-d '{
  "data": {
    "type": "boardSubscriptionSettings",
    "attributes": {
      "notifyReply": true,
      "digestFrequencyHours": 12
    }
  }
}' \
'https://learningmanager.adobe.com/primeapi/v2/boardSubscriptionSettings'
```

### Example response - 200 OK {#example-response-update-settings}

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/boardSubscriptionSettings"
  },
  "data": {
    "id": "1010",
    "type": "boardSubscriptionSettings",
    "attributes": {
      "digestFrequencyHours": 12,
      "notifyComment": true,
      "notifyNewPost": true,
      "notifyReply": true
    }
  }
}
```

### Response codes {#response-codes-update-settings}

|Status|Meaning|
|---|---|
|200|The request succeeded. The account-level settings were updated, and the response contains the current settings.|
|400|A generic bad request error.|
|401|The request is missing valid credentials, or access was denied due to invalid credentials.|

## API to retrieve account-level settings {#api-get-settings}

### Purpose of the API {#purpose-get-settings}

When users subscribe to a board, Adobe Learning Manager can notify them about activity in that board through digest emails. Account-level settings determine which types of activity trigger a notification and how frequently the digest is sent.

This API lets you retrieve those settings. Use it to display the current notification configuration in your application, or to verify the settings before you build features that depend on them.

### Endpoint {#endpoint-get-settings}

```http
GET /primeapi/v2/boardSubscriptionSettings
```

|Property|Value|
|---|---|
|Scope|`admin:read`|
|Response format|`application/vnd.api+json;charset=UTF-8`|

### Example request {#example-request-get-settings}

```bash
curl -X GET \
--header 'Accept: application/vnd.api+json' \
--header 'Authorization: oauth <access-token>' \
'https://learningmanager.adobe.com/primeapi/v2/boardSubscriptionSettings'
```

### Example response - 200 OK {#example-response-get-settings}

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/boardSubscriptionSettings"
  },
  "data": {
    "id": "1010",
    "type": "boardSubscriptionSettings",
    "attributes": {
      "digestFrequencyHours": 24,
      "notifyComment": true,
      "notifyNewPost": true,
      "notifyReply": true
    }
  }
}
```

### Resource schema {#resource-schema-get-settings}

**`boardSubscriptionSettings` attributes**

|Field|Type|Description|
|---|---|---|
|`notifyNewPost`|boolean|Whether subscribers are notified when a new post is added to a board.|
|`notifyComment`|boolean|Whether subscribers are notified when a comment is added to a post.|
|`notifyReply`|boolean|Whether subscribers are notified when a reply is added to a comment.|
|`digestFrequencyHours`|integer|How often, in hours, the digest email is sent. Valid values range from 1 to 168 (one week). Use this value to tell users how often to expect the digest email. For example, show "Daily" when the value is 24 and "Weekly" when the value is 168.|

### Response codes {#response-codes-get-settings}

|Status|Meaning|
|---|---|
|200|The request succeeded. The response contains the account-level board subscription settings.|
|400|A generic bad request error.|
|401|The request is missing valid credentials, or access was denied due to invalid credentials.|

### Use this API in your integration {#integration-get-settings}

A common use case is a notification preferences screen that shows how board subscription emails are configured for the account.

1. When your application's notification preferences screen loads, call `GET /boardSubscriptionSettings`.
1. Show which types of activity trigger a notification and how often the digest email is sent, using the values in the response.

## API to retrieve board subscribers {#api-get-subscribers}

### Purpose of the API {#purpose-get-subscribers}

Retrieve the list of users who are subscribed to a specific board. Users who are subscribed to a board are notified about new activity in it. This API returns the users who are currently subscribed to a given board, along with details about when and by whom each subscription was created.

Use this API to display a subscriber list in your application, to audit who receives updates for a board, or to sync board subscription data with an external system.

The response is paginated. Use the `page[offset]` and `page[limit]` query parameters to move through large subscriber lists. The data returned is subject to the permissions of the calling user on the requested board.

### Endpoint {#endpoint-get-subscribers}

```http
GET /primeapi/v2/boards/{id}/subscribers
```

|Property|Value|
|---|---|
|Scope|`admin:read`|
|Response format|`application/vnd.api+json;charset=UTF-8`|

### Parameters {#parameters-get-subscribers}

|Parameter|In|Required|Default|Description|
|---|---|---|---|---|
|`id`|path|Yes|NA|The ID of the board whose subscribers you want to retrieve. Access is subject to the caller's permissions on the board.|
|`page[offset]`|query|No|0|The starting position of the records to return.|
|`page[limit]`|query|No|10|The number of subscribers to return per page. The maximum allowed value is 200.|

### Example request {#example-request-get-subscribers}

```bash
curl -X GET \
--header 'Accept: application/vnd.api+json' \
--header 'Authorization: oauth <access-token>' \
'https://learningmanager.adobe.com/primeapi/v2/boards/1234/subscribers?page[offset]=0&page[limit]=50'
```

### Example response - 200 OK {#example-response-get-subscribers}

```json
{
  "data": [
    {
      "id": "1234:5678",
      "type": "boardSubscriber",
      "attributes": {
        "boardId": 1234,
        "dateSubscribed": 1757000000000,
        "subscribedByUserId": 5678,
        "user": {
          "id": "5678",
          "name": "Jane Doe",
          "email": "jane.doe@example.com",
          "avatarUrl": "https://example.com/avatars/5678.png",
          "bio": "Learning enthusiast",
          "contentLocale": "en-US",
          "uiLocale": "en-US",
          "timeZoneCode": "PST",
          "userType": "INTERNAL",
          "state": "ACTIVE",
          "profile": "Learner",
          "roles": ["Learner"],
          "gamificationEnabled": true,
          "pointsEarned": 120,
          "pointsRedeemed": 20,
          "enrollOnClick": true,
          "preferredResolution": "720p",
          "lastLoginDate": "2026-09-23T18:12:04.000Z"
        }
      }
    }
  ]
}
```

### Resource schema {#resource-schema-get-subscribers}

The response includes a new resource, `boardSubscriber`. Its attributes include `boardId`, `dateSubscribed`, `subscribedByUserId`, and `user`. The embedded user object has subscriber information such as the user ID, name, email, profile, and roles, and other user metadata.

**`boardSubscriber` attributes**

|Field|Type|Description|
|---|---|---|
|`id`|string|Opaque subscription ID.|
|`type`|string|The resource type.|
|`boardId`|number|ID of the board the user is subscribed to.|
|`dateSubscribed`|number|Timestamp of when the user subscribed to the board.|
|`subscribedByUserId`|number|ID of the user who created the subscription.|
|`user`|object|Details of the subscribed user (embedded, see below).|

**`user` (embedded, inside a subscriber)**

|Field|Type|Description|
|---|---|---|
|`id`|string|Opaque user ID.|
|`name`|string|Display name of the user.|
|`email`|string|Email address of the user.|
|`avatarUrl`|string|URL of the user's profile picture.|
|`bio`|string|Short biography of the user.|
|`binUserId`|string|Internal identifier of the user.|
|`userUniqueId`|string|Unique identifier of the user in the account.|
|`userType`|string|Type of user, for example, internal or external.|
|`state`|string|Current state of the user account.|
|`profile`|string|Profile assigned to the user.|
|`roles`|array of strings|Roles held by the user.|
|`contentLocale`|string|Locale in which the user prefers to view content.|
|`uiLocale`|string|Locale used for the user interface.|
|`timeZoneCode`|string|Time zone configured for the user.|
|`preferredResolution`|string|Preferred video resolution of the user.|
|`enrollOnClick`|boolean|Whether the user is enrolled automatically on selecting a learning object.|
|`gamificationEnabled`|boolean|Whether gamification is enabled for the user.|
|`pointsEarned`|number|Total gamification points earned by the user.|
|`pointsRedeemed`|number|Total gamification points redeemed by the user.|
|`lastLoginDate`|string|Date and time of the user's most recent login.|
|`fields`|object|Custom user fields and their values.|
|`metadata`|object|Additional metadata associated with the user.|

### Response codes {#response-codes-get-subscribers}

|Status|Meaning|
|---|---|
|200|The request succeeded. The response contains the subscribers of the board.|
|400|A generic bad request error. For example, the board ID or a pagination value is malformed.|
|401|The request is missing valid credentials, or access was denied due to invalid credentials.|

### Use this API in your integration {#integration-get-subscribers}

A common use case is an admin or moderator view that shows everyone who receives updates for a board.

1. When the view loads, call this endpoint with the board ID and a `page[limit]` value suited to your layout (up to 200).
1. Display the `user.name`, `user.email`, and `dateSubscribed` values for each subscriber.
1. If the number of records returned equals `page[limit]`, there might be more subscribers. Call the endpoint again, increasing `page[offset]` by the page size, until a page returns fewer records than requested.

## API to subscribe users to a board {#api-subscribe-users}

### Purpose of the API {#purpose-subscribe-users}

Subscribe one or more users to a discussion board so that they receive digest emails for it. Identify users by user ID, by email address (resolved to user IDs within the account), or both. You can add multiple users in a single request. See [Bulk subscriptions](#bulk-subscriptions).

### Endpoint {#endpoint-subscribe-users}

```http
POST /primeapi/v2/boards/{id}/subscribers
```

|Property|Value|
|---|---|
|Scope|`admin:write`|
|Request format|`application/vnd.api+json;charset=UTF-8`|
|Response format|`application/vnd.api+json;charset=UTF-8`|

### Parameters {#parameters-subscribe-users}

|Parameter|In|Required|Description|
|---|---|---|---|
|`id`|path|Yes|The ID of the board to subscribe users to.|

### Request body {#request-body-subscribe-users}

Send the users as attributes of a `boardSubscriberBulkRequest` resource. At least one of `userIds` or `emails` is required.

|Field|Type|Description|
|---|---|---|
|`data.attributes.userIds`|array of numbers|The IDs of the users to subscribe.|
|`data.attributes.emails`|array of strings|The email addresses of the users to subscribe. Each address is resolved to a user ID within the account.|

### Example request {#example-request-subscribe-users}

```bash
curl -X POST \
--header 'Content-Type: application/vnd.api+json;charset=UTF-8' \
--header 'Accept: application/vnd.api+json' \
--header 'Authorization: oauth <access-token>' \
-d '{
  "data": {
    "type": "boardSubscriberBulkRequest",
    "attributes": {
      "userIds": [
        1234,
        5678
      ],
      "emails": [
        "abc@xyz.com"
      ]
    }
  }
}' \
'https://learningmanager.adobe.com/primeapi/v2/boards/1010/subscribers'
```

### Example response - 207 Multi-Status {#example-response-subscribe-users}

```json
{
  "added": [
    {
      "userId": "12345",
      "status": "SUCCESS"
    }
  ],
  "failed": [
    {
      "userId": "78910",
      "errorCode": "NO_BOARD_ACCESS"
    }
  ]
}
```

**Response attributes**

|Field|Type|Description|
|---|---|---|
|`added`|array|The users who were subscribed. Each entry has a `userId` and a `status`. Users who were already subscribed are also reported here as successes.|
|`failed`|array|The users who couldn't be subscribed. Each entry has a `userId` and an `errorCode`, for example `NO_BOARD_ACCESS`.|

### Response codes {#response-codes-subscribe-users}

|Status|Meaning|
|---|---|
|207|Multi-Status. The request was processed and the response lists the result for each user in `added` and `failed`.|
|400|A generic bad request error.|
|401|The request is missing valid credentials, or access was denied due to invalid credentials.|
|404|The requested resource, such as the board, wasn't found.|
|409|The board is inactive, deleted, or retired, so the whole request is rejected.|

### Bulk subscriptions {#bulk-subscriptions}

Use bulk subscription to add multiple users to a discussion board in a single request. Bulk subscription helps reduce the number of API calls that you need to manage subscribers. It is useful when:

* An instructor manages multiple cohorts.
* A cohort manager needs access to many discussion boards.
* An external system synchronizes board subscriptions in batch.
* Multiple instructors need to be subscribed during cohort creation.

#### Bulk add behavior

A bulk request can contain user IDs, email addresses, or a mix of both. Each user is processed independently.

#### Idempotent behavior

Bulk add is idempotent. If a user is already subscribed to the board, the request succeeds, no duplicate subscription is created, and the existing subscription remains unchanged. This lets clients retry requests safely.

#### Partial success

Some users can be subscribed while others fail validation. The operation doesn't fail because one or more users are invalid.

|Case|Result|
|---|---|
|The user exists and has access to the board|Success|
|The user is already subscribed|Success|
|The user doesn't have access to the board|Failure (`NO_BOARD_ACCESS`)|
|The user doesn't exist|Failure|
|The user is inactive|Failure|
|The user was deleted|Failure|

#### Response format

Bulk subscription returns HTTP 207 Multi-Status with an `added` result and a `failed` result for each user, as in the [example response](#example-response-subscribe-users).

#### Common validation failures

* **The user has no access to the board.** If a user doesn't have visibility to the board, `NO_BOARD_ACCESS` is returned for that user. The remaining users continue to be processed normally.
* **The board is inactive, deleted, or retired.** If the board isn't eligible for subscriptions, the request is rejected with HTTP 409 Conflict.
* **The user is invalid.** If a user account doesn't exist, is inactive, or was deleted, the operation returns a failure entry for that user.

## API to unsubscribe a user from a board {#api-unsubscribe-user}

### Purpose of the API {#purpose-unsubscribe-user}

Unsubscribe a user from a discussion board. After the subscription is removed, the user no longer receives notifications and digest emails for that board.

### Endpoint {#endpoint-unsubscribe-user}

```http
DELETE /primeapi/v2/boards/{id}/subscribers/{userId}
```

|Property|Value|
|---|---|
|Scope|`admin:write`|
|Response format|`application/vnd.api+json;charset=UTF-8`|

### Parameters {#parameters-unsubscribe-user}

|Parameter|In|Required|Description|
|---|---|---|---|
|`id`|path|Yes|The ID of the board.|
|`userId`|path|Yes|The ID of the user to unsubscribe.|

### Example request {#example-request-unsubscribe-user}

```bash
curl -X DELETE \
--header 'Accept: application/vnd.api+json' \
--header 'Authorization: oauth <access-token>' \
'https://learningmanager.adobe.com/primeapi/v2/boards/1234/subscribers/5678'
```

### Example response - 204 No Content {#example-response-unsubscribe-user}

The response has no body.

### Response codes {#response-codes-unsubscribe-user}

|Status|Meaning|
|---|---|
|204|The request succeeded. The user was unsubscribed from the board.|
|400|A generic bad request error.|
|401|The request is missing valid credentials, or access was denied due to invalid credentials.|
|404|The requested resource, such as the board or the subscription, wasn't found.|

## Bookmark API ordering and retired content handling {#bookmark-api-ordering-retired-content}

### Purpose of the API

Learners bookmark trainings they want to revisit. Before this change, the bookmark APIs returned bookmarks in no particular order. Integrations, especially headless implementations, couldn't show the most recently saved bookmarks first. Learners with many bookmarks had to scroll through older items to find recent ones.

Bookmarks to retired learning objects also stayed in the list. Selecting one led to a "Page not found" error.

This change improves the bookmark APIs in two ways:

* Bookmarks are returned in chronological order, newest first.
* Bookmarks to retired learning objects are no longer returned.

No new endpoints, parameters, or response attributes are introduced. Existing integrations continue to work without changes.

### Base URL and conventions

The bookmark APIs use the following base path and conventions:

|Item|Value|
|---|---|
|Base path|`/primeapi/v2`|
|Content type|`application/vnd.api+json`|
|Authentication|OAuth token with learner read access|
|Default order|Newest bookmark first|
|New parameters|None|
|Response structure|Unchanged|

### Endpoints

#### Endpoints that return bookmarks

The following endpoints return bookmarks in the new order:

|Endpoint|Returns|
|---|---|
|`GET /primeapi/v2/learningObjects?filter.bookmarks=true`|Learning objects the learner has bookmarked|
|`GET /primeapi/v2/bookmarks`|The learner's bookmarks|

#### Get bookmarked learning objects in order

`GET /primeapi/v2/learningObjects?filter.bookmarks=true`

<!-- Content Review by Claude: Please confirm the endpoint list. The dev-to-QE hand-off confirms ordering for GET /learningObjects?filter.bookmarks=true. The PRD (ALMER-442) also lists GET /primeapi/v2/bookmarks. Please also confirm the OAuth scope. -->

Returns the learning objects the calling learner has bookmarked. The most recently bookmarked item is first, and the oldest is last.

**Scope:** Learner read access

The endpoint accepts the following query parameter:

|Parameter|In|Required|Description|
|---|---|---|---|
|`filter.bookmarks`|query|Yes|Set to `true` to return only the learning objects the learner has bookmarked|

**Sample request**

```http
GET /primeapi/v2/learningObjects?filter.bookmarks=true
Accept: application/vnd.api+json
Authorization: oauth <access-token>
```

**Sample 200 OK response**

The learner bookmarked Getting Started with Adobe Analytics first, Building Workspace Projects second, and Advanced Segmentation in Adobe Analytics last. The response lists them from newest to oldest. Other attributes are omitted for brevity.

```json
{
  "data": [
    {
      "id": "course:2400162",
      "type": "learningObject",
      "attributes": {
        "name": "Advanced Segmentation in Adobe Analytics"
      }
    },
    {
      "id": "course:2400160",
      "type": "learningObject",
      "attributes": {
        "name": "Building Workspace Projects"
      }
    },
    {
      "id": "course:2400159",
      "type": "learningObject",
      "attributes": {
        "name": "Getting Started with Adobe Analytics"
      }
    }
  ]
}
```

>[!NOTE]
>
>The new order is the default behavior and applies to all accounts.

### Bookmark ordering

#### How bookmarks are ordered

Bookmarks are sorted by the date the learner saved them, from newest to oldest. For example, if a learner bookmarks course A, then course B, and then course C, the response lists course C first, course B second, and course A last.

If a bookmarked LO appearing at 10th position for instance is "unsaved" and later bookmarked again, then it will appear as recent bookmarked and at first in the list.

Integrations that previously sorted bookmarks on the client can remove that logic and display the results in the order returned.

### Retired content handling

#### How retired learning objects are handled

Bookmarks to retired learning objects aren't returned in the response, regardless of whether the learner is enrolled in the learning object.

Retired learning objects that are bookmarked will not show up unless the learner is enrolled to it. 

Learners no longer see bookmarks that lead to a "Page not found" error. The bookmark is hidden from the results, not deleted.

### Compatibility

This change doesn't break existing API consumers:

* The endpoints and their parameters are unchanged.
* The response structure is unchanged, and no attributes are added or removed.
* Only the order of results and the exclusion of retired learning objects differ from earlier behavior.

### Use this API in your integration

A common use case is a "Saved for later" list in a headless learner experience. You want learners to see their most recent bookmarks first, without links to retired content.

1. Call `GET /primeapi/v2/learningObjects?filter.bookmarks=true` when the learner opens the list.
2. Display the learning objects in the order returned. The first item is the most recently bookmarked.
3. Remove any client-side sorting or retired-content filtering you added as a workaround.
4. Show a count of bookmarks using the number of items in the response. Bookmarks to retired learning objects are no longer included.

### API support for multi-enrolled instances in Leaner Compliance Widget in Learner app {#api-multienrolled-instances-lc-widget}

The public API supports this behavior through an optional query parameter on the existing enrollments endpoint. If you omit the parameter, the API returns the same results as before, so existing integrations, including headless implementations, continue to work unchanged.

**Endpoint**

GET /primeapi/v2/enrollments

**Query parameter**

includeMultiInstanceEnrollments (optional)

**Query**

https://learningmanagerstage1.adobe.com/primeapi/v2/enrollments?page\[limit\]=10&filter.loTypes=course&includeHierarchicalEnrollments=false&includeMultiInstanceEnrollments=true&sort=dateEnrolled

**Value**

true. False by default.

**Response body**

{

"links": {

"self": "[https://learningmanagerstage1.adobe.com/primeapi/v2/enrollments?page\[limit\]=10&filter.loTypes=course&sort=dateEnrolled&includeHierarchicalEnrollments=false&includeMultiInstanceEnrollments=true](https://learningmanagerstage1.adobe.com/primeapi/v2/enrollments?page%5blimit%5d=10&filter.loTypes=course&sort=dateEnrolled&includeHierarchicalEnrollments=false&includeMultiInstanceEnrollments=true)",

"next": "[https://learningmanagerstage1.adobe.com/primeapi/v2/enrollments?page\[limit\]=10&filter.loTypes=course&sort=dateEnrolled&includeHierarchicalEnrollments=false&includeMultiInstanceEnrollments=true&page\[cursor\]=eyJjb3Vyc2VNdWx0aSI6MCwiam9iQWlkIjowLCJjb3Vyc2UiOjEwLCJsZWFybmluZ1Byb2dyYW0iOjAsImNlcnRpZmljYXRpb24iOjB9](https://learningmanagerstage1.adobe.com/primeapi/v2/enrollments?page%5blimit%5d=10&filter.loTypes=course&sort=dateEnrolled&includeHierarchicalEnrollments=false&includeMultiInstanceEnrollments=true&page%5bcursor%5d=eyJjb3Vyc2VNdWx0aSI6MCwiam9iQWlkIjowLCJjb3Vyc2UiOjEwLCJsZWFybmluZ1Byb2dyYW0iOjAsImNlcnRpZmljYXRpb24iOjB9)"

},

"data": \[

{

"id": "course:15067_30122_3400468",

"type": "learningObjectInstanceEnrollment",

"attributes": {

"completionDeadline": "2026-02-24T10:50:45.000Z",

"enrollmentSource": "MGR_APPROVAL",

"hasPassed": false,

"progressPercent": 0,

"score": 0,

"state": "PENDING_APPROVAL"

},

"relationships": {

"learner": {

"data": {

"id": "3400468",

"type": "user"

}

},

"learningObject": {

"data": {

"id": "course:15067",

"type": "learningObject"

}

},

"loInstance": {

"data": {

"id": "course:15067_30122",

"type": "learningObjectInstance"

}

},

"loResourceGrades": {

"data": \[

{

"id": "course:15067_30122_41715_1_3400468",

"type": "learningObjectResourceGrade"

}

\]

}

}

},

{

"id": "course:1108800_1997400_3400468",

"type": "learningObjectInstanceEnrollment",

"attributes": {

"enrollmentSource": "SELF_ENROLL",

"hasPassed": false,

"progressPercent": 0,

"score": 0,

"state": "PENDING_APPROVAL"

},

"relationships": {

"learner": {

"data": {

"id": "3400468",

"type": "user"

}

},

"learningObject": {

"data": {

"id": "course:1108800",

"type": "learningObject"

}

},

"loInstance": {

"data": {

"id": "course:1108800_1997400",

"type": "learningObjectInstance"

}

},

"loResourceGrades": {

"data": \[

{

"id": "course:1108800_1997400_2174574_0_3400468",

"type": "learningObjectResourceGrade"

}

\]

}

}

},

{

"id": "course:2027668_3707328_3400468",

"type": "learningObjectInstanceEnrollment",

"attributes": {

"enrollmentSource": "MGR_APPROVAL",

"hasPassed": false,

"progressPercent": 0,

"score": 0,

"state": "PENDING_APPROVAL"

},

"relationships": {

"learner": {

"data": {

"id": "3400468",

"type": "user"

}

},

"learningObject": {

"data": {

"id": "course:2027668",

"type": "learningObject"

}

},

"loInstance": {

"data": {

"id": "course:2027668_3707328",

"type": "learningObjectInstance"

}

},

"loResourceGrades": {

"data": \[

{

"id": "course:2027668_3707328_2665897_0_3400468",

"type": "learningObjectResourceGrade"

}

\]

}

}

},

{

"id": "course:2030067_3709862_3400468",

"type": "learningObjectInstanceEnrollment",

"attributes": {

"enrollmentSource": "MGR_APPROVAL",

"hasPassed": false,

"progressPercent": 0,

"score": 0,

"state": "PENDING_APPROVAL"

},

"relationships": {

"learner": {

"data": {

"id": "3400468",

"type": "user"

}

},

"learningObject": {

"data": {

"id": "course:2030067",

"type": "learningObject"

}

},

"loInstance": {

"data": {

"id": "course:2030067_3709862",

"type": "learningObjectInstance"

}

},

"loResourceGrades": {

"data": \[

{

"id": "course:2030067_3709862_2668467_0_3400468",

"type": "learningObjectResourceGrade"

}

\]

}

}

},

{

"id": "course:3081896_5749155_3400468",

"type": "learningObjectInstanceEnrollment",

"attributes": {

"enrollmentSource": "MGR_APPROVAL",

"hasPassed": false,

"progressPercent": 0,

"score": 0,

"state": "PENDING_APPROVAL"

},

"relationships": {

"learner": {

"data": {

"id": "3400468",

"type": "user"

}

},

"learningObject": {

"data": {

"id": "course:3081896",

"type": "learningObject"

}

},

"loInstance": {

"data": {

"id": "course:3081896_5749155",

"type": "learningObjectInstance"

}

},

"loResourceGrades": {

"data": \[

{

"id": "course:3081896_5749155_3737554_0_3400468",

"type": "learningObjectResourceGrade"

},

{

"id": "course:3081896_5749155_3737555_0_3400468",

"type": "learningObjectResourceGrade"

}

\]

}

}

},

{

"id": "course:2037893_3717940_3400468",

"type": "learningObjectInstanceEnrollment",

"attributes": {

"enrollmentSource": "MGR_APPROVAL",

"hasPassed": false,

"progressPercent": 0,

"score": 0,

"state": "PENDING_APPROVAL"

},

"relationships": {

"learner": {

"data": {

"id": "3400468",

"type": "user"

}

},

"learningObject": {

"data": {

"id": "course:2037893",

"type": "learningObject"

}

},

"loInstance": {

"data": {

"id": "course:2037893_3717940",

"type": "learningObjectInstance"

}

},

"loResourceGrades": {

"data": \[

{

"id": "course:2037893_3717940_3676856_0_3400468",

"type": "learningObjectResourceGrade"

}

\]

}

}

},

{

"id": "course:3049434_5713130_3400468",

"type": "learningObjectInstanceEnrollment",

"attributes": {

"completionDeadline": "2020-05-05T18:29:59.000Z",

"enrollmentSource": "MGR_APPROVAL",

"hasPassed": false,

"progressPercent": 0,

"score": 0,

"state": "PENDING_APPROVAL"

},

"relationships": {

"learner": {

"data": {

"id": "3400468",

"type": "user"

}

},

"learningObject": {

"data": {

"id": "course:3049434",

"type": "learningObject"

}

},

"loInstance": {

"data": {

"id": "course:3049434_5713130",

"type": "learningObjectInstance"

}

},

"loResourceGrades": {

"data": \[

{

"id": "course:3049434_5713130_3693595_0_3400468",

"type": "learningObjectResourceGrade"

}

\]

}

}

},

{

"id": "course:2001397_3679403_3400468",

"type": "learningObjectInstanceEnrollment",

"attributes": {

"enrollmentSource": "MGR_APPROVAL",

"hasPassed": false,

"progressPercent": 0,

"score": 0,

"state": "PENDING_APPROVAL"

},

"relationships": {

"learner": {

"data": {

"id": "3400468",

"type": "user"

}

},

"learningObject": {

"data": {

"id": "course:2001397",

"type": "learningObject"

}

},

"loInstance": {

"data": {

"id": "course:2001397_3679403",

"type": "learningObjectInstance"

}

},

"loResourceGrades": {

"data": \[

{

"id": "course:2001397_3679403_2635974_0_3400468",

"type": "learningObjectResourceGrade"

}

\]

}

}

},

{

"id": "course:2037862_3717900_3400468",

"type": "learningObjectInstanceEnrollment",

"attributes": {

"enrollmentSource": "MGR_APPROVAL",

"hasPassed": false,

"progressPercent": 0,

"score": 0,

"state": "PENDING_APPROVAL"

},

"relationships": {

"learner": {

"data": {

"id": "3400468",

"type": "user"

}

},

"learningObject": {

"data": {

"id": "course:2037862",

"type": "learningObject"

}

},

"loInstance": {

"data": {

"id": "course:2037862_3717900",

"type": "learningObjectInstance"

}

},

"loResourceGrades": {

"data": \[

{

"id": "course:2037862_3717900_3676816_0_3400468",

"type": "learningObjectResourceGrade"

}

\]

}

}

},

{

"id": "course:2037837_3717863_3400468",

"type": "learningObjectInstanceEnrollment",

"attributes": {

"completionDeadline": "2020-02-29T18:29:59.000Z",

"enrollmentSource": "SELF_ENROLL",

"hasPassed": false,

"progressPercent": 0,

"score": 0,

"state": "OTHER"

},

"relationships": {

"learner": {

"data": {

"id": "3400468",

"type": "user"

}

},

"learningObject": {

"data": {

"id": "course:2037837",

"type": "learningObject"

}

},

"loInstance": {

"data": {

"id": "course:2037837_3717863",

"type": "learningObjectInstance"

}

},

"loResourceGrades": {

"data": \[

{

"id": "course:2037837_3717863_3597363_0_3400468",

"type": "learningObjectResourceGrade"

}

\]

}

}

}

\]

}

## Last access date for learning path enrollment {#api-last-access-date-lp-enrollment}

Adobe Learning Manager lets you store custom metadata, such as a last access date, on a learning path enrollment. You set and read the metadata through the API. This helps you track time-bound access to learning paths that you assign.

## About learning path enrollment metadata

You can already set a last access date on a course enrollment through the API. That date controls how long a learner can access the course. Learning path enrollments now support a generic metadata field, so you can store a last access date or any other value that you want to track.

You do not need to turn on the field or send a special header. The field is empty until you set it.

>[!NOTE]
>
>The metadata is for your own tracking. Adobe Learning Manager does not update it when learners open a learning path or its courses, and it does not control access to the learning path. It is also not propagated to the courses in the path. Each course keeps its own last access date, so courses in the same path can have different dates. Continue to manage course-level access expiration separately.

### Metadata rules {#metadata-rules}

* The value must be a JSON object. A string, number, Boolean, or array returns a 400 error with the message `metadata must be a JSON object`.
* You can use any keys. Adobe Learning Manager does not validate keys or values, and it does not enforce a date format. The examples in this article use epoch milliseconds, the same format as course dates.
* A PATCH request replaces the entire metadata object. It does not merge with existing values, so keys that you leave out are removed.
* Setting `"metadata": null` clears all metadata and returns 200.
* A request with an empty `attributes` object, or without a `metadata` key, leaves the stored metadata unchanged.
* When no metadata is set, or after you clear it, the `metadata` key is not in the response.

## Set metadata on an existing enrollment

Use an admin token.

Send a PATCH request to the following endpoint, where `{enrollmentId}` is the learning path enrollment ID in the format `learningProgram:<lpId><instanceId><userId>`:

```
PATCH /primeapi/v2/users/{userId}/enrollments/{enrollmentId}
```

Use this request body:

```json
{
  "data": {
    "id": "<enrollmentId>",
    "type": "learningObjectInstanceEnrollment",
    "attributes": {
      "metadata": {
        "lastAccessDate": 1745337600000
      }
    }
  }
}
```

### Set metadata when you enroll a learner

Use an admin token.

Send a POST request with the learning path and instance IDs. Include an optional `metadata` object in the request body.

```
POST /primeapi/v2/users/{userId}/enrollments?loId=<lpId>&loInstanceId=<instanceId>
```

* If `metadata` is not a JSON object, the request returns 400 and the user is not enrolled.
* If the user is already enrolled, the request returns 200 and changes nothing. To change metadata for an existing enrollment, use the PATCH request.
* The response does not include the metadata. Send a GET request to read it.

### Retrieve metadata

You can retrieve metadata with an admin or a learner token. The requests differ by token type.

| Token | Get one enrollment | List learning path enrollments |
|---|---|---|
| Admin | `GET /primeapi/v2/users/{userId}/enrollments/{enrollmentId}` | `GET /primeapi/v2/users/{userId}/enrollments?filter.loTypes=learningProgram` |
| Learner | `GET /primeapi/v2/enrollments/{enrollmentId}`<br>`GET /primeapi/v2/learningObjects/{id}?include=enrollment` | `GET /primeapi/v2/enrollments?filter.loTypes=learningProgram` |

>[!NOTE]
>
>The `include=enrollment` parameter works only with a learner token. It is not supported for the admin role.

The response returns the `metadata` object with the learning path enrollment.

### Use metadata in headless and external portals

External portals and integrations use the same API calls. Use the request that matches the token your portal uses.

* **Show the value in your portal:** Send the GET request for your token type from the table above, and read the `metadata` object from the response.
* **Update the value from an external system, such as a commerce platform:** Send the PATCH request with an admin token.

## Job API: Export Report Builder reports with generateCustomReport {#api-job-report-builder-exports}

Adobe Learning Manager December 2026 release adds a new job type, `generateCustomReport`, to the Job API. Use it to export any report you created in Report Builder, in an automated way, by passing the report ID.

Combined with the new L2 quiz dataset in Report Builder, you can now:

* Export question-level (L2) quiz data across multiple courses and modules in a single report, instead of running `generateQuizReport` once for each course.
* Automate recurring exports, for example, a daily incremental export to your data warehouse or BI tool.

Existing job types, including `generateQuizReport`, are unchanged.

### Before you begin

* You must be an Admin. The `generateCustomReport` job type isn't available to other roles.
* Create and save the report in Report Builder first. For L2 quiz data, build the report from the L2 quiz dataset, and include the question-level fields you need, such as question text, learner response, score, attempt number, and answered-on date.
* Note the report's ID. You pass it in the request as `reportId`.

### Create a job

**Endpoint**

```
POST /primeapi/v2/jobs
```

**Request body**

```json
{
  "data": {
    "type": "job",
    "attributes": {
      "description": "Daily L2 quiz export",
      "jobType": "generateCustomReport",
      "payload": {
        "reportId": "1478"
      }
    }
  }
}
```

**Attributes**

| Attribute | Required | Description |
|---|---|---|
| `jobType` | Yes | Must be `generateCustomReport`. |
| `payload.reportId` | Yes | The ID of the saved Report Builder report, as a string. Must be a positive integer, passed as a string, for example `"1478"`. Sending a number, 0, a negative, a decimal or an empty value returns an error. |
| `description` | No | A description of your choice for the job. |
| `callbackUrl` | No | A URL to call when the job completes. Works the same way as for other job types. |
| `payload.filters` | No | See the section below. |

### Override the date filter (optional) {#override-date-filter}

```json
"payload": {
  "reportId": "1478",
  "filters": [
    { "columnName": "L2 Quiz - Response - Timestamp", "operator": "gte", "val": "2026-11-15T00:00:00.000Z" }
  ]
}
```

* It replaces the report's saved date filter for this run only. The export covers `val` (inclusive) up to the time the job runs.
* `columnName` uses the format `<Dataset name> - <Field name>`. It must match a date filter that already exists in the report. It isn't case-sensitive, but spacing and hyphens must match exactly.
* `operator` is optional, and only `gte` is allowed.
* `val` is an ISO 8601 UTC time within the last 7 days. Times are truncated to the second.
* You can override several columns. An empty list means the saved filters are used.
* Use case: a daily incremental export that starts where the previous one ended.

### Errors returned when you create a job

| Cause | Message |
|---|---|
| `reportId` missing | `reportId is required` |
| `reportId` isn't a positive integer string | `reportId must be a positive integer string` |
| Date not in ISO format | `filters.val must be in ISO format, e.g. 2020-01-01T18:30:00.000Z` |
| Date older than 7 days, or in the future | `filters.val must be within the last 7 days` |
| Operator other than `gte` | `filters.operator must be gte` |
| Same column given twice | `Duplicate filter column: <column>` |
| Column isn't a filter in the report | `Unsupported custom report filter column: <column>` |
| A job for the same report is still running | `There exists an similar job with id = <jobId> which has not finished yet` |

Only problems with the saved report definition are detected when the job runs. In that case, the job status becomes `Failed`, and no reason is returned.

### Report requirements

The job fails with an error message if the report doesn't meet these conditions:

* The report definition includes a relative date filter, for example, last 7 days.
* Every date filter in the report must cover 7 days or less, not just one.
* Fixed date ranges, with a set start and end date, aren't supported, and the job fails.
* A report with no date filter fails. This includes reports built on datasets that have no date field.

>[!NOTE]
>
>The POST request is validated immediately. An invalid request is rejected with HTTP 400, and the reason is in `source.info`.

### Check the job status and download the report

**Endpoint**

```
GET /primeapi/v2/jobs/{jobId}
```

The response uses the same structure as other job types. When the job completes, `status.code` is `Completed`, and `status.data.s3Url` contains the download link.

```json
{
  "data": {
    "type": "job",
    "id": "12345",
    "attributes": {
      "jobType": "generateCustomReport",
      "payload": {
        "reportId": "1478"
      },
      "status": {
        "code": "Completed",
        "data": {
          "s3Url": "valid for 7 days"
        }
      }
    }
  }
}
```

The API returns `Submitted`, `Completed` and `Failed`. The file is a single CSV named `report.csv`.

>[!NOTE]
>
>The download URL is valid for seven days. Download the file as soon as the job completes.

>[!IMPORTANT]
>
>Anyone with the link can download the file without signing in. Handle the link as you would the data it contains.

**Failed job sample**

```json
"status": { "code": "Failed" }
```

### Limits

Only one `generateCustomReport` job for a report can run at a time. A second request is rejected until the first finishes.

### L2 quiz report output

When you build a report from the L2 quiz dataset in Report Builder and export it with `generateCustomReport`, the output has these characteristics:

* The output is a single CSV file named `report.csv`. The module is a column in the file. If you select a course, the report returns only its quiz modules.
* Each row represents one learner's response to one question in one attempt.
* Data refreshes at the standard Report Builder interval (approximately every 15 minutes).
* Date and time values are in your account's time zone. The column header shows the time zone, for example, `L2 Quiz - Response - Timestamp (America/Argentina/Salta)`.

### Fields in the L2 quiz dataset

| Category | Fields |
|---|---|
| Learner | User ID |
| Course | Course ID, Course Instance ID, Course Name |
| Module | Module ID, Module Name, Module Version |
| Question | Question ID, Question Text, Correct Answer, Interaction Type |
| Response | Response Answer, Achieved Score, Maximum Possible Score, Is Correct, Response Timestamp |
| Attempt | Attempt Number |

>[!NOTE]
>
>The L2 quiz dataset isn't linked to other Report Builder datasets. Learner name, email, manager, and custom attributes aren't available in this report. To match a row to a learner, use the User ID.

You can also export reports built on other Report Builder datasets with `generateCustomReport`. The fields available in the output depend on the dataset.

## APIs to create and manage the Zoom connector

Use these APIs to manage Zoom connections in Adobe Learning Manager. You can retrieve existing connections, save Zoom credentials, create or update connections, configure access permissions for user groups and custom roles, and enable or disable a connection.

### Setup Zoom connector APIs

Setting up and managing a Zoom connector takes four API calls. Make them in this order:

| Step | API | What it does |
|---|---|---|
| 1 | `POST /ctr/authcred/uuid/20012` | Saves the Zoom credentials. |
| 2 | `POST /ctr/app/esconnect` | Creates the Zoom connection, or updates an existing one. |
| 3 | `PUT /ctr/xtsa/{connectionId}/access` | Sets the user groups and custom roles that can use the connection. |
| 4 | `POST /ctr/xtsas/{connectionId}/enable` | Enables or disables the connection. |

>[!NOTE]
>
>These APIs use the logged-in Integration Admin session. They don't use an API key or an OAuth token.

### Base URL and conventions

The Zoom connector APIs use the following conventions:

| Item | Value |
|---|---|
| Base URL | `https://learningmanagerstage1.adobe.com` |
| Content type | `application/json` |
| Authentication | Session of a logged-in Integration Admin |
| Required headers | `content-type`, `accept`, `x-acap-caller-role: ROLE_INTEGRATIONADMIN`, `x-csrf-token`, and `Cookie` |
| Integration catalog UUID for Zoom | `20012` |
| Connection limit | 50 Zoom connections |

The `x-csrf-token` value is embedded in the Integration Admin page HTML as `csrfToken`. The `Cookie` header carries the session cookies of the logged-in admin.

### Before you begin

- Sign in as an Integration Admin.
- Create a Zoom Server-to-Server OAuth app. Note its client ID, client secret, and account ID. You also need the email address of the Zoom super admin.
- Call `GET /ctr/xtsas/canCreateAccount/25`. It returns `true` if you can create another Zoom connection.

### Step 1: Save the Zoom credentials {#save-credentials}

Call this API before you create or update a connection. It stores the credentials that the connector uses to connect to Zoom.

```
POST /ctr/authcred/uuid/20012
```

To update an existing connection, add the `connectionId` query parameter:

```
POST /ctr/authcred/uuid/20012?connectionId={connectionId}
```

The request body is the credentials as JSON text. It is a JSON string that contains JSON, not a nested object. Include the outer quotes.

| Key | Description |
|---|---|
| `clientId` | The client ID of the Zoom app. |
| `clientSecret` | The client secret of the Zoom app. This value is sensitive. |
| `accountId` | The Zoom account ID. |
| `superAdmin` | The email address of the Zoom super admin. |

Sample request body:

```
"{\"clientId\":\"<ZOOM_CLIENT_ID>\", \"clientSecret\":\"<ZOOM_CLIENT_SECRET>\", \"accountId\":\"<ZOOM_ACCOUNT_ID>\", \"superAdmin\":\"<ADMIN_EMAIL>\"}"
```

Sample `200 OK` response:

```json
{
  "code": 0,
  "description": "Success"
}
```

`code: 0` means that the credentials were saved.

### Step 2: Create or update the Zoom connection {#create-connection}

This API creates a Zoom connection. The same endpoint also updates an existing connection.

```
POST /ctr/app/esconnect
```

The request body has the following fields:

| Field | Required | Description |
|---|---|---|
| `UUID` | Yes | The integration catalog UUID. Use `20012` for Zoom. |
| `listOfConnections` | Yes | The connections to create. Send one item. |
| `listOfConnections[].name` | Yes | The display name of the connector, for example `Zoom_Partner_X`. |
| `listOfConnections[].tag` | Yes | Send an empty string (`""`) when you create a connector. Omit it when you update one. |
| `listOfConnections[].credentialsJson` | Yes | The credentials as JSON text. Use the same string that you sent in step 1. |
| `listOfConnections[].schedules` | Yes | The sync schedule. Send `objectUUID` 10002, `priority` 1, and `type` 1. |
| `listOfConnections[].id` | Update only | The ID of the connection to update, for example `3474737`. |

Sample request body:

```json
{
  "UUID": 20012,
  "listOfConnections": [
    {
      "name": "Zoom_Example",
      "tag": "",
      "credentialsJson": "{\"clientId\":\"<ZOOM_CLIENT_ID>\", \"clientSecret\":\"<ZOOM_CLIENT_SECRET>\", \"accountId\":\"<ZOOM_ACCOUNT_ID>\", \"superAdmin\":\"<ADMIN_EMAIL>\"}",
      "schedules": [
        { "objectUUID": 10002, "priority": 1, "type": 1 }
      ]
    }
  ]
}
```

Sample `200 OK` response:

```json
[3474737]
```

The response is a JSON array that contains the ID of the new connection. Use this ID in steps 3 and 4 and in any follow-up calls.

### Create and update compared

| Difference | Create | Update |
|---|---|---|
| `listOfConnections[].id` | Not sent | The connection ID |
| `listOfConnections[].tag` | `""` | Not sent |
| Credentials call in step 1 | `POST /ctr/authcred/uuid/20012` | `POST /ctr/authcred/uuid/20012?connectionId={id}` |

### Step 3: Set who can use the connection {#set-access}

This API defines which user groups and custom roles can use the connection.

```
PUT /ctr/xtsa/{connectionId}/access
```

The path uses the singular `xtsa` for one connection. The plural `xtsas` is the collection of connections.

The request body is a JSON array. Each item grants access to one user group or custom role.

| Field | Required | Description |
|---|---|---|
| `accessType` | Yes | `USER_GROUP` or `CUSTOM_ROLE`. |
| `accessId` | Yes | The ID of the user group or custom role, as a string. |

Sample request body:

```json
[
  { "accessType": "USER_GROUP", "accessId": "<groupId>" },
  { "accessType": "CUSTOM_ROLE", "accessId": "<roleId>" }
]
```

The API returns `204 No Content` with no body when the access list is saved.

>[!NOTE]
>
>The request replaces the whole access list. It doesn't append to it. Anything that isn't in the body loses access. To remove all access, send an empty array (`[]`).

### Step 4: Enable or disable the connection {#enable-disable}

This API turns a connection on or off. Use it after you create the connection, whenever you need to change its state.

```
POST /ctr/xtsas/{connectionId}/enable
```

The path uses the plural `xtsas`, like the list and delete calls. The access call in step 3 uses the singular `xtsa`.

| Path parameter | Type | Description |
|---|---|---|
| `connectionId` | Number | The ID of the connection. It is the `id` returned by `GET /ctr/xtsas`, and the ID returned in step 2. |

The request body has the following fields:

| Field | Type | Required | Description |
|---|---|---|---|
| `objectUUID` | Number | Yes | The sync object of the connection. Use `10002`, the same value that you sent in `schedules[].objectUUID` in step 2. |
| `operation` | Number | Yes | Send `1`. |
| `val` | Boolean | Yes | The new state of the connection. Send `false` to disable the connection. Send `true` to enable it. |

Sample request body to disable a connection:

```json
{
  "objectUUID": 10002,
  "operation": 1,
  "val": false
}
```

Sample request body to enable a connection:

```json
{
  "objectUUID": 10002,
  "operation": 1,
  "val": true
}
```

Sample request to disable a connection:

```bash
curl -X POST 'https://learningmanagerstage1.adobe.com/ctr/xtsas/<connectionId>/enable' \
  -H 'accept: application/json' \
  -H 'content-type: application/json' \
  -H 'x-acap-caller-role: ROLE_INTEGRATIONADMIN' \
  -H 'x-csrf-token: <CSRF_TOKEN>' \
  -H 'Cookie: <SESSION_COOKIES>' \
  --data '{"objectUUID":10002,"operation":1,"val":false}'
```

To confirm the new state, call `GET /ctr/xtsas`, find the connection by `id`, and check its `enabled` flag.

>[!NOTE]
>
>The `x-acap-caller-role` header must match the role of the active profile. For these APIs, use `ROLE_INTEGRATIONADMIN`.

### Manage the connection after you create it

You can use the following calls with the connection ID:

| Purpose | Call |
|---|---|
| Enable or disable a connection | `POST /ctr/xtsas/{connectionId}/enable` |
| Read the access list of one connection | `GET /ctr/xtsa/{connectionId}/access` |
| Read access for all Zoom connections | `GET /ctr/xtsas/access?UUID=20012` |
| List all connections. Zoom connections have `extsysRefId` 25. | `GET /ctr/xtsas` |
| View a connection | `GET /ctr/app/connection/{id}/object/10002` |
| Delete a connection permanently | `DELETE /ctr/xtsas/{id}` |

>[!NOTE]
>
>The view call returns the client secret in clear text. Treat the client secret as sensitive, and rotate it if it is exposed. Don't commit or share session cookies, CSRF tokens, or credentials, including in HAR files and copied cURL commands.

### Use these APIs in your integration

A common use case is an automated setup of a Zoom connector for a new account or partner.

1. Call `GET /ctr/xtsas/canCreateAccount/25` to confirm that you can create another connection.
2. Call `POST /ctr/authcred/uuid/20012` with the Zoom credentials.
3. Call `POST /ctr/app/esconnect` with the connector name, the same credentials string, and the sync schedule. Read the connection ID from the response.
4. Call `PUT /ctr/xtsa/{connectionId}/access` with the user groups and custom roles that can use the connection.
5. Call `POST /ctr/xtsas/{connectionId}/enable` with `val` set to `true` or `false` to enable or disable the connection. Then call `GET /ctr/xtsas` and check the `enabled` flag to confirm the state.
6. To change the credentials later, repeat steps 2 and 3 with the connection ID.

## Public Catalog Search API reference

Use the Public Catalog Search API to search, list, and filter the learning objects that you make public with Public Catalog in Adobe Learning Manager. Call the API from your custom or headless front end to build catalog pages, search boxes, filters, and course availability displays for visitors who aren't signed in.

The API returns only learning objects that are available through Public Catalog.

### Before you begin

1. An Administrator activates Public Catalog and selects the catalogs to expose.
2. Copy the **Search service URL** from **Settings** > **Public Catalog** > **Data delivery**. It includes your environment, account ID, and UUID.
3. Add the domains of your front end to **Allow listed domains**. This is required if you deliver content through your own custom or headless front end.

#### Base URL and endpoints

Every endpoint uses the following base URL. Copy it from the **Search service URL** field. Don't build it by hand.

[https://{host}/almsearch/api/v1/{env}/{accountId}/{uuid}](https://{host}/almsearch/api/v1/{env}/{accountId}/{uuid})

| **Path parameter** | **Type** | **Description** |
|----|----|----|
| env | string | Environment segment, for example stage1. |
| accountId | string | Your Adobe Learning Manager account ID, a 64-bit integer written as a string. |
| uuid | string | The identifier that authorizes requests to your account. |

Paths are case-sensitive. For example, searchfilters is lowercase.

| **Method** | **Path** | **Purpose** |
|----|----|----|
| POST | /search | Search or list learning objects. |
| GET | /filterableData | Get the filter values available in your account. |
| GET | /learningObjectIds | List the IDs of public learning objects. |
| GET | /loSummary | Get seat and waitlist data for the instances of a course. |
| POST | /categories | Get catalogs, recommendation roles, and recommendation products. |
| POST | /searchfilters | Suggest catalog, skill, and tag names as a visitor types. |

All successful responses use HTTP 200. A POST request requires a JSON body, even if all fields are optional. Send {} rather than no body. GET requests have no body.

### Authorization

The API doesn't use a bearer token. The account ID and UUID in the URL authorize each request. If the UUID doesn't match your account's configuration, most endpoints return HTTP 401.

Treat the UUID as a secret:

* Don't commit the URL to public repositories.
* Remove the UUID from logs and shared examples.
* If you call the API from browser code, anyone who views your page can see the URL. Call the API from your server when you need to keep the URL private.

The API doesn't define a rate-limit response. Your deployment can apply additional access controls, such as allowed domains.

### Request and response conventions

| **Convention** | **Detail** |
|----|----|
| Request header | Send Content-Type: application/json on POST requests. Send Accept: application/json on all requests. |
| Response encoding | JSON, UTF-8. |
| IDs | IDs are strings. |
| Arrays | Sets are returned as arrays of distinct values, in no guaranteed order. |
| Null values | Most responses omit properties that have no value. Empty arrays and objects aren't generally omitted. |
| Unknown request fields | Unknown top-level fields are ignored. Unknown keys inside filters.term, filters.terms, and filters.range return an error. |
| Examples | Examples in this reference use synthetic data. |

Not every learning object contains every field. A field in an example doesn't guarantee that every response includes it.

### Learning Objects the API returns

`Search`, `learningObjectIds`, and the recommendation data in `categories` return a learning object only when all of the following are true:

* It's a course, learning path, certification, or job aid.
* It's published and open for enrollment, or otherwise active.
* It belongs to a catalog that is enabled and public. If the default catalog is enabled and public, all learning objects in your account meet this condition.
* It's available through **Public Catalog** for your account.

Responses translate internal values to public values. Learning paths appear as learningProgram, and all qualifying states appear as **Published**.

Other endpoints use different scopes, which their sections describe.

### POST /search

Searches public learning objects. If query is null, omitted, or empty, the endpoint lists learning objects instead.

```
POST {baseUrl}/search?page=0&size=10\
Content-Type: application/json

```

#### Query parameters

| **Name** | **Type** | **Default** | **Description** |
|----|----|----|----|
| page | integer | 0 | Zero-based page number. The offset is page * size. |
| size | integer | 10 | Number of results per page. The maximum is 1000. |

This endpoint uses offset pagination. Very deep pages can fail because of backend result-window limits.

#### Request body

| **Field** | **Type** | **Required** | **Description** |
|----|----|----|----|
| query | string | No | Text to search for. If empty or omitted, the endpoint lists learning objects. |
| filters | object | No | Filters to apply. Send {} for no filters. See [Filters](https://word-edit.officeapps.live.com/we/wordeditorframe.aspx?new=1&ui=en-US&rs=en-US&mscc=1&hid=70F851A2-90AA-0001-383D-04A932A38E59&wopisrc=https%3A%2F%2Fadobe.sharepoint.com%2Fsites%2FD-ALP%2F_vti_bin%2Fwopi.ashx%2Ffiles%2Fbdc33f847de7467794be30f88524d995&wdenableroaming=1&jsapi=1&jsapiver=inline&corrid=4f2836e3-4a21-a03e-e084-535bf4331d78&usid=4f2836e3-4a21-a03e-e084-535bf4331d78&newsession=1&sftc=1&uih=sharepointcom&uihit=docaspx-inline&muv=1&ats=PairwiseBroker&cac=1&sams=1&mtf=1&sfp=1&sdp=1&hch=1&hwfh=1&dchat=1&afdflight=63&sc=%7B%22pmo%22%3A%22https%3A%2F%2Fadobe.sharepoint.com%22%2C%22pmshare%22%3Atrue%7D&wdlcid=en-US&ctp=LeastProtected&rct=Normal&csiro=1&wdredirectionreason=Unified_SingleFlush&wdorigin=Other#filters). |
| sort | object | No | Sort order. See [Sort](https://word-edit.officeapps.live.com/we/wordeditorframe.aspx?new=1&ui=en-US&rs=en-US&mscc=1&hid=70F851A2-90AA-0001-383D-04A932A38E59&wopisrc=https%3A%2F%2Fadobe.sharepoint.com%2Fsites%2FD-ALP%2F_vti_bin%2Fwopi.ashx%2Ffiles%2Fbdc33f847de7467794be30f88524d995&wdenableroaming=1&jsapi=1&jsapiver=inline&corrid=4f2836e3-4a21-a03e-e084-535bf4331d78&usid=4f2836e3-4a21-a03e-e084-535bf4331d78&newsession=1&sftc=1&uih=sharepointcom&uihit=docaspx-inline&muv=1&ats=PairwiseBroker&cac=1&sams=1&mtf=1&sfp=1&sdp=1&hch=1&hwfh=1&dchat=1&afdflight=63&sc=%7B%22pmo%22%3A%22https%3A%2F%2Fadobe.sharepoint.com%22%2C%22pmshare%22%3Atrue%7D&wdlcid=en-US&ctp=LeastProtected&rct=Normal&csiro=1&wdredirectionreason=Unified_SingleFlush&wdorigin=Other#sort). |
| lang | array of strings | No | Ordered locale preferences for response text, for example ["en_US","fr_FR"]. |
| queryMatchType | string | No | Set phrase_prefix to match the start of phrases, which suits typeahead. Any other value, or no value, uses the default strategy. |
| includeOrQueryInSearch | boolean | No | Default true. Broadens the default text match so that results that match some of the words also appear. Has no effect in listing mode or with phrase_prefix. |

**Text search.** A text query searches localized names and descriptions across locales, including skill and catalog names. Name matches rank higher than description matches.

**Localization.** lang chooses the language of the text in the response. It doesn't limit which localized fields can match. The API compares the first two letters of each preference in order, and falls back to the first available nonempty value. A localized field can be an empty string. For overview and long descriptions, the default locale is en_US.

#### Sort

| **Field** | **Type** | **Description** |
|----|----|----|
| name | string | Field to sort by. dateCreated and publishDate are supported aliases for the creation and publication dates. |
| order | string | asc or desc, case-insensitive. |

If you omit sort, text searches return results in relevance order. Only publishDate and dateCreated are documented sort fields. Other fields aren't validated, and an unsupported field or invalid order can cause the request to fail.

#### Filters

All filter keys are case-sensitive.

| **Field** | **Type** | **Combination** |
|----|----|----|
| terms | object: filter key → array of strings | OR within a key. AND across keys. |
| term | object: filter key → string | Single-value filters. |
| range | object: filter key → array of range objects | OR between ranges for the same key. AND across keys. |

**filters.terms keys**

All values are arrays of strings, including numeric IDs and levels.

| **Key** | **Values and behavior** |
|----|----|
| loType | course, learningProgram, certification, jobAid. |
| loId | Up to **25** typed IDs, for example course:101. Bare IDs are accepted but can match more than one type. Unknown IDs don't return an error. They match nothing. |
| tags | Exact tag strings. |
| authors | Author **IDs**, not display names. |
| deliveryType | Classroom, Virtual Classroom, Blended, Self Paced, Activity. |
| loSkillNames | Exact skill names. |
| loSkillLevels | Skill level ID strings. |
| catalogNames | Catalog names. Only enabled catalogs match. Unknown names match nothing. |
| cities | Exact city names. The response field is named city. |
| availability | seatAvailable, waitlistAvailable. Multiple values combine with OR. Classroom, virtual classroom, and blended courses must have an instance with the flag. Other learning objects pass this filter. |
| recommendationRoleNames | Exact recommendation role names. |
| recommendationProductNames | Exact recommendation product names. |
| recommendationRoleLevels | Recommendation role level strings. |
| recommendationProductLevels | Recommendation product level strings. |

Role and product names and levels are filtered independently. Filtering on a name and a level doesn't mean that the level belongs to that name.

**filters.term keys**

| **Key** | **Value** | **Behavior** |
|----|----|----|
| enrollmentDeadlinePassed | String "true" or "false" | Despite the name, "true" keeps learning objects whose latest enrollment deadline hasn't passed, or that have no deadline. "false" adds no restriction. Send a string, not a JSON boolean. |

**filters.range keys**

Each range object has optional string fields gt, gte, lt, and lte. These are exclusive and inclusive lower and upper bounds.

| **Key** | **Bound format** |
|----|----|
| duration | Numeric string, in the same unit as the duration response field. |
| publishDate | Date-time string. |
| dateCreated | Date-time string. |
| averageRating | Numeric string on a 0–5 scale, for example "4.5". |
| ratingsCount | Numeric string. |
| price | Numeric string. The API doesn't provide a currency or convert currencies. |
| sessionStartTime | Date-time string, matched against session start times. |
| sessionEndTime | Date-time string, matched against session end times. |

**Date-time format:** yyyy-MM-dd'T'HH:mm:ss.SSS'Z', for example 2026-11-01T00:00:00.000Z. Use UTC.

**Range rules**

* Use at most one lower bound (gt or gte) and one upper bound (lt or lte) per range. Don't combine gt with gte, or lt with lte.
* Session ranges require **both** sessionStartTime and sessionEndTime, with one nonempty range object each.
* Session start bounds can't be earlier than the start of the current day (UTC).
* When you supply a start lower bound, the span to the latest end bound can't be negative and can't exceed **366 calendar days**.

#### Example request

```
BASE_URL='https://search.example.com/almsearch/api/v1/stage1/950001/REPLACE_WITH_UUID'
curl --request POST "$BASE_URL/search?page=0&size=10" 
--header 'Content-Type: application/json' 
--header 'Accept: application/json' 
--data '{
"query": "leadership",
"lang": ["en_US"],
"queryMatchType": "phrase_and_match",
"includeOrQueryInSearch": true,
"filters": {
"terms": {
"loType": ["course"],
"deliveryType": ["Self Paced"]
},
"range": {
"averageRating": [{"gte": "4.0"}]
}
},
"sort": {"name": "publishDate", "order": "desc"}
}'

```

To list learning objects, send `{"filters":{},"lang":["en_US"]}` to the same URL.

#### Response

| **Field** | **Type** | **Description** |
|----|----|----|
| results | array of PublicSearchResponse | The current page. [] if nothing matches. |
| request | object | The request as the service interpreted it, including defaults. It isn't necessarily identical to what you sent. |
| self | string | Absolute URL for the current page. |
| next | string | URL for the next page. Omitted when the page contains fewer results than size. A full last page can still include next, and following it returns no results. |
| count | integer | Total number of matches, not the page length. For very large result sets, the total can be approximate. |

To get the next page, send a **POST request with the same body** to the next URL. Don't send a GET request. The next URL keeps page and size and doesn't preserve other query parameters.

```
{
"results": [
{
"loId": "course:101",
"loType": "course",
"status": "Published",
"name": "Leadership foundations",
"briefDescription": "Build leadership skills.",
"deliveryType": "Self Paced",
"duration": 3600,
"authors": ["Example Author"],
"tags": ["leadership"],
"catalogInfo": [{"id": "10", "name": "Default Catalog"}]
}
],
"request": {
"filters": {},
"lang": ["en_US"],
"includeOrQueryInSearch": true
},
"self": "<https://search.example.com/almsearch/api/v1/stage1/950001/REPLACE_WITH_UUID/search?page=0&size=10>",
"count": 1
}

```

### GET /filterableData

Returns the filter values that exist across your account. Use it to build filter controls. It isn't conditioned on a search query. It takes no parameters and isn't paginated.

`GET {baseUrl}/filterableData`

`curl "$BASE_URL/filterableData" --header 'Accept: application/json'`

#### Response

| **Field** | **Type** | **Description** |
|----|----|----|
| terms | object: filter key → array of strings | Available multi-value filters. |
| range | object: filter key → array of strings | The distinct values that exist. These aren't minimum and maximum bounds or predefined buckets. |
| term | object: filter key → array of strings | Available single-value filter data. |

Each filter returns up to **1000** distinct values. Filters with no values are absent. terms.availability always contains seatAvailable and waitlistAvailable. range.averageRating values use a one-decimal 0–5 scale.

```
{
"terms": {
"loType": ["course", "learningProgram"],
"deliveryType": ["Self Paced"],
"tags": ["leadership"],
"catalogNames": ["Default Catalog"],
"loId": ["course:101", "learningProgram:102"],
"availability": ["seatAvailable", "waitlistAvailable"]
},
"range": {
"duration": ["3600"],
"averageRating": ["4.5"],
"ratingsCount": ["12"]
},
"term": {}
}

```

**Important:** Don't pass every returned facet value straight into /search filters. In particular, the authors values are display names, but the authors search filter expects author IDs. Enrollment-deadline values are deadlines, not the "true" and "false" strings that the enrollmentDeadlinePassed filter expects.

If the UUID is invalid, the endpoint returns HTTP 401 with {}.

### GET /learningObjectIds

Lists the typed IDs of public learning objects. It takes no parameters and isn't paginated.

`GET {baseUrl}/learningObjectIds`

`bash`

`curl "\$BASE_URL/learningObjectIds" --header 'Accept: application/json'`

#### Response

| **Field** | **Type** | **Description** |
|----|----|----|
| loIds | array of strings | Distinct typed IDs, such as course:101, learningProgram:102, certification:103, and jobAid:104. [] if there are none. |

The endpoint returns at most **10,000** IDs, so it isn't guaranteed to be a complete export. No ordering is guaranteed.

```
{
"loIds": ["course:101", "learningProgram:102", "jobAid:104"]
}
```

### GET /loSummary

Returns seat and waitlist data for each instance of a course.

`GET {baseUrl}/loSummary?loId=course%3A101`

| **Query parameter** | **Type** | **Required** | **Description** |
|----|----|----|----|
| loId | string | Yes | The typed ID of a course, for example course:101. The API uses the part after the last colon as the course ID. |

```
curl --get "$BASE_URL/loSummary"
--data-urlencode 'loId=course:101'
--header 'Accept: application/json'

```

#### Response

| **Field** | **Type** | **Description** |
|----|----|----|
| results | array of LOSummaryResponseEntity | Up to **1000** instance summaries. Not paginated. |
| count | integer | Total matches. Can exceed the number of returned entries. |

```
{
"results": [
{
"instanceId": "201",
"courseId": "101",
"accountId": "950001",
"seatConsumed": 15,
"seatLimit": 20,
"waitlistLimit": null,
"waitlistCount": 0,
"seatAvailable": true,
"waitlistAvailable": true
}
],
"count": 1
}

```

If nothing matches, the response is `{"results":[],"count":0}`. If you omit loId, the endpoint returns HTTP 400. If the UUID is invalid, it returns HTTP 401 with `{"results":null,"count":0}`.

This endpoint checks the UUID, the account, and the course. It doesn't check whether the course is itself available through Public Catalog. Use `search` to find public courses.

An HTTP 200 response with an empty or partial body doesn't always prove that every lookup succeeded.

### POST /categories

Gets catalogs, recommendation roles, and recommendation products.

```
POST {baseUrl}/categories
Content-Type: application/json

```

#### Request body

| **Field** | **Type** | **Default** | **Description** |
|----|----|----|----|
| includeCatalogInfo | boolean | false | Include catalogs. |
| includeRecommendationRoles | boolean | false | Include recommendation roles. |
| includeRecommendationProducts | boolean | false | Include recommendation products. |
| catalogIds | array of strings | None | Return only these catalogs, for example ["10","11"]. |
| roleIds | array of strings | None | Return only these roles. Accepts "923" or "recommendationRole:924". |
| productIds | array of strings | None | Return only these products. Accepts "23" or "recommendationProduct:24". |
| lang | string | None | Accepted, but doesn't currently change the response. |
| page | integer | 0 | Zero-based page, applied separately to each category list that you don't filter by ID. |
| size | integer | 10 | Page size for each category list, not for the whole response. |

Behavior to know:

* {} returns {}. An ID list doesn't turn on its include flag. Set the flag too.
* A nonempty ID list **bypasses pagination** for its category, up to 10,000 entries. An empty list means no ID filter.
* For role and product IDs, the API uses the part after the last colon, and only if it's numeric. It discards invalid entries. A nonempty list that contains only invalid IDs returns no entries. It doesn't fall back to an unfiltered list.
* Response order doesn't follow request order.

#### Example request

```
{
"includeRecommendationRoles": true,
"includeRecommendationProducts": true,
"includeCatalogInfo": true,
"catalogIds": ["10"],
"roleIds": ["recommendationRole:923"],
"productIds": ["recommendationProduct:23"],
"lang": "en_US",
"page": 0,
"size": 10
}
```

#### Response

| **Field** | **Type** | **Description** |
|----|----|----|
| catalogInfo | array of CatalogInfo | Present only when requested and nonempty. Enabled, public catalogs only. |
| recommendationRoles | array of RecommendationRoleInfo | Present only when requested and nonempty. |
| recommendationProducts | array of RecommendationRoleInfo | Present only when requested and nonempty. Same shape as roles. |

Roles and products come from the learning objects that are visible through Public Catalog. Without an ID filter, entries have a name and levels, and no id. With an ID filter, IDs are returned as `recommendationRole`:<id> and `recommendationProduct`:<id>. Every role receives the same account-wide set of levels. The levels aren't mapped per role name. The same applies to products.

```
{
"catalogInfo": [
{"id": "10", "name": "Leadership", "description": "Leadership learning"}
],
"recommendationRoles": [
{"id": "recommendationRole:923", "name": "Manager", "levels": ["1", "2"]}
],
"recommendationProducts": [
{"id": "recommendationProduct:23", "name": "Example Product", "levels": ["1"]}
]
}

```

If there are no entries, the response is {}. If the UUID is invalid, the endpoint returns HTTP 401. An unexpected failure returns HTTP 500 with {}.

```
curl --request POST "$BASE_URL/categories"
--header 'Content-Type: application/json'
--data '{"includeCatalogInfo":true,"page":0,"size":10}'
```

### POST /searchfilters

Suggests catalog, skill, and tag names as a visitor types. It doesn't search learning objects.

```
POST {baseUrl}/searchfilters
Content-Type: application/json
```

#### Request body

| **Field** | **Type** | **Default** | **Description** |
|----|----|----|----|
| query | string | None | The text typed so far. If null or empty, the endpoint returns HTTP 200 with {}. The service lowercases and trims the query. |
| filterLoType | string | None | Required when query has a value. catalog, skill, tag, or a comma-separated combination. Case-insensitive. |
| size | integer | 10 | Maximum matches fetched **for each type**, not the total response length. |

Duplicate types are removed. Unknown types are ignored when at least one valid type remains. If no valid type remains, the endpoint returns HTTP 500 with {}. If filterLoType is missing or empty for a nonempty query, the endpoint returns HTTP 400.

Don't rely on a whitespace-only query behaving like an empty string.

#### Response

| **Field** | **Type** | **Description** |
|----|----|----|
| catalogs | array of strings | Catalog names. Present only if you requested catalog. |
| skills | array of strings | Skill names. Present only if you requested skill. |
| tags | array of strings | Tag names. Present only if you requested tag. |

A requested type with no matches returns []. A type that you didn't request is omitted. Results are names, not IDs. The service limits matches by size before it removes duplicate names, so you can get fewer distinct names than size. No ordering, count, or pagination is provided.

Matching uses the start of the typed phrase. Catalog names come from enabled, public catalogs. Skills and tags aren't limited to the learning objects in a current search.

```
curl --request POST "$BASE_URL/searchfilters"
--header 'Content-Type: application/json'
--data '{"query":"lead","filterLoType":"catalog,skill,tag","size":10}'

```

```
{
"catalogs": ["Leadership"],
"skills": ["Leadership fundamentals"],
"tags": ["leadership"]
}
```

### Response schemas

#### PublicSearchResponse

Fields with no value are omitted. Which fields appear depends on the learning object type and its data.

| **Field** | **Type** | **Description** |
|----|----|----|
| loId | string | Typed ID, \<loType\>:\<id\>. |
| loType | string | course, learningProgram, certification, or jobAid. |
| status | string | Published. |
| name | string | Localized name. Can be an empty string. |
| description | string | Localized overview, for courses, learning paths, and certifications. Not populated for job aids. |
| briefDescription | string | Localized short description. Can be an empty string. |
| deliveryType | string | Classroom, Virtual Classroom, Blended, Self Paced, or Activity. An unknown raw value is returned unchanged. |
| duration | integer | Duration, with no unit conversion. |
| publishDate | string | Publication date. |
| dateCreated | string | Creation date. |
| authors | array of strings | Author display names. [] if none. The authors filter uses IDs. |
| tags | array of strings | Tags, for courses and job aids. |
| loSkillNames | array of strings | Skill names. |
| loSkillLevels | array of strings | Skill level IDs, not display labels. |
| averageRating | number | Average rating, for courses and learning paths. See [Usage notes](https://word-edit.officeapps.live.com/we/wordeditorframe.aspx?new=1&ui=en-US&rs=en-US&mscc=1&hid=70F851A2-90AA-0001-383D-04A932A38E59&wopisrc=https%3A%2F%2Fadobe.sharepoint.com%2Fsites%2FD-ALP%2F_vti_bin%2Fwopi.ashx%2Ffiles%2Fbdc33f847de7467794be30f88524d995&wdenableroaming=1&jsapi=1&jsapiver=inline&corrid=4f2836e3-4a21-a03e-e084-535bf4331d78&usid=4f2836e3-4a21-a03e-e084-535bf4331d78&newsession=1&sftc=1&uih=sharepointcom&uihit=docaspx-inline&muv=1&ats=PairwiseBroker&cac=1&sams=1&mtf=1&sfp=1&sdp=1&hch=1&hwfh=1&dchat=1&afdflight=63&sc=%7B%22pmo%22%3A%22https%3A%2F%2Fadobe.sharepoint.com%22%2C%22pmshare%22%3Atrue%7D&wdlcid=en-US&ctp=LeastProtected&rct=Normal&csiro=1&wdredirectionreason=Unified_SingleFlush&wdorigin=Other#usage-notes). |
| ratingsCount | integer | Number of ratings, for courses and learning paths. |
| thumbnailImageUrl | string | Thumbnail URL. |
| loInstances | array of [LOInstance](https://word-edit.officeapps.live.com/we/wordeditorframe.aspx?new=1&ui=en-US&rs=en-US&mscc=1&hid=70F851A2-90AA-0001-383D-04A932A38E59&wopisrc=https%3A%2F%2Fadobe.sharepoint.com%2Fsites%2FD-ALP%2F_vti_bin%2Fwopi.ashx%2Ffiles%2Fbdc33f847de7467794be30f88524d995&wdenableroaming=1&jsapi=1&jsapiver=inline&corrid=4f2836e3-4a21-a03e-e084-535bf4331d78&usid=4f2836e3-4a21-a03e-e084-535bf4331d78&newsession=1&sftc=1&uih=sharepointcom&uihit=docaspx-inline&muv=1&ats=PairwiseBroker&cac=1&sams=1&mtf=1&sfp=1&sdp=1&hch=1&hwfh=1&dchat=1&afdflight=63&sc=%7B%22pmo%22%3A%22https%3A%2F%2Fadobe.sharepoint.com%22%2C%22pmshare%22%3Atrue%7D&wdlcid=en-US&ctp=LeastProtected&rct=Normal&csiro=1&wdredirectionreason=Unified_SingleFlush&wdorigin=Other#loinstance) | Instances, for courses, learning paths, and certifications. Omitted for job aids. |
| catalogInfo | array of [CatalogInfo](https://word-edit.officeapps.live.com/we/wordeditorframe.aspx?new=1&ui=en-US&rs=en-US&mscc=1&hid=70F851A2-90AA-0001-383D-04A932A38E59&wopisrc=https%3A%2F%2Fadobe.sharepoint.com%2Fsites%2FD-ALP%2F_vti_bin%2Fwopi.ashx%2Ffiles%2Fbdc33f847de7467794be30f88524d995&wdenableroaming=1&jsapi=1&jsapiver=inline&corrid=4f2836e3-4a21-a03e-e084-535bf4331d78&usid=4f2836e3-4a21-a03e-e084-535bf4331d78&newsession=1&sftc=1&uih=sharepointcom&uihit=docaspx-inline&muv=1&ats=PairwiseBroker&cac=1&sams=1&mtf=1&sfp=1&sdp=1&hch=1&hwfh=1&dchat=1&afdflight=63&sc=%7B%22pmo%22%3A%22https%3A%2F%2Fadobe.sharepoint.com%22%2C%22pmshare%22%3Atrue%7D&wdlcid=en-US&ctp=LeastProtected&rct=Normal&csiro=1&wdredirectionreason=Unified_SingleFlush&wdorigin=Other#cataloginfo) | Catalogs that contain the learning object. |
| city | array of strings | Cities, for courses. The property name is singular. |
| recommendationRoles | array of objects | Recommendation roles: id, name, levels. Omitted if empty. |
| recommendationProducts | array of objects | Recommendation products: id, name, levels. Omitted if empty. |

In `recommendationRoles` and `recommendationProducts`, names and levels aren't paired. Every name receives the merged set of levels for that learning object. Don't use an id that contains null, such as `recommendationRole:null`.

#### LOInstance

| **Field** | **Type** | **Description** |
|----|----|----|
| id | string | Instance ID. |
| name | string | Instance name. |
| status | string | Active, Retired, or Deleted. |
| price | number | The learning object's price, repeated on every instance. It isn't a separate price for each instance. |

#### LOSummaryResponseEntity

| **Field** | **Type** | **Description** |
|----|----|----|
| instanceId | string | Instance ID. |
| courseId | string | Course ID. |
| accountId | string | Account ID. |
| seatConsumed | integer | Seats in use. 0 if absent. |
| seatLimit | integer or null | Always returned. null means unlimited. |
| waitlistLimit | integer or null | Always returned. null means unlimited. |
| waitlistCount | integer | Number of waitlisted learners. 0 if absent. |
| seatAvailable | boolean | Whether seats are available. Omitted if unknown. |
| waitlistAvailable | boolean | Whether the waitlist accepts learners. Omitted if unknown. |

#### CatalogInfo

| **Field**   | **Type** | **Description**                                    |
|-------------|----------|----------------------------------------------------|
| id          | string   | Catalog ID.                                        |
| name        | string   | Catalog name.                                      |
| description | string   | Catalog description. Returned by `categories` only. |

#### RecommendationRoleInfo and RecommendationProductInfo

Both use this schema in `categories` responses.

| **Field** | **Type** | **Description** |
|----|----|----|
| id | string | Prefixed ID. Returned only when you filter by ID. |
| name | string | Role or product name. |
| levels | array of strings | Account-wide distinct levels for the category. Can be empty. |

### Errors

The API doesn't use one error format for every failure. Some failures return a JSON error object, some return an empty response object, and some return a plain HTTP 401 response whose body depends on the server.

#### Error object

| **Field** | **Type** | **Description** |
|----|----|----|
| status | string | Status name, for example BAD_REQUEST or UNAUTHORIZED. The HTTP status code is the real status. |
| code | string | Optional error code. |
| title | string | Summary. |
| detail | string | Optional detail. |
| source | object | Optional. {"info":"\<parameterName\>"}. |

```
{
"status": "BAD_REQUEST",
"code": "SIZE_ERROR",
"title": "Page size exceeded",
"detail": "The max supported value for the page size is 1000"
}
```

#### Failures

| **Cause** | **HTTP status** | **Response** |
|----|----|----|
| Missing body, malformed JSON, or a field of the wrong type | 400 | Error object, title Invalid Request Body. |
| loId missing on /loSummary | 400 | Error object, title Missing Parameter, source.info set to loId. |
| size above 1000 on /search | 400 | Error object, code SIZE_ERROR, title Page size exceeded. |
| More than 25 values in filters.terms.loId | 400 | Error object, code SIZE_ERROR, title Too many loIds. |
| Unknown key in filters.term, filters.terms, or filters.range | 400 | Error object, code UNSUPPORTED_FILTER. |
| Invalid date or session range | 400 | Error object. Some failures set code RANGE_ERROR. |
| Other invalid input, such as a non-numeric query parameter or invalid sort | 400 | Error object, title Generic Error. Check your input. |
| Nonempty query without filterLoType on /searchfilters | 400 | Plain error. Body depends on the server. |
| Invalid UUID on /search, /categories, or /searchfilters | 401 | Plain error. Body depends on the server. |
| Invalid UUID on /filterableData | 401 | {} |
| Invalid UUID on /loSummary | 401 | {"results":null,"count":0} |
| /searchfilters request with no valid type | 500 | {} |
| Unexpected failure on /categories or /searchfilters | 500 | {} |
| A lookup that fails inside the service | Often 200 | Empty or partial body. |

Your client shouldn't require every non-2xx body to match the error object. Errors raised before the request reaches the API, such as routing and content-negotiation errors, can return other bodies.

### Caching

Responses from every endpoint except  `learningObjectIds` can be cached on the server. By default, cached responses last about 15 minutes. Changes that you make in Adobe Learning Manager can therefore take time to appear in API responses.

| **Endpoint**    | **A cached response is shared by requests with the same** |
|-----------------|-----------------------------------------------------------|
| /search         | Account, request body, page, and size.                    |
| /filterableData | Account.                                                  |
| /loSummary      | Account and loId.                                         |
| /categories     | UUID and request body, **except page**.                   |
| /searchfilters  | UUID and request body.                                    |

### API limits

| **Item** | **Limit** |
|----|----|
| search size | 1000 |
| filters.terms.loId values | 25 |
| Session range span | 366 calendar days |
| filterableData values per filter | 1000 |
| learningObjectIds IDs | 10,000 |
| loSummary entries | 1000 |
| categories entries for an ID-filtered or unfiltered category | 10,000 |
| searchfilters size default | 10, per type |

No endpoint returns a complete-export cursor. Don't use these endpoints to export all of your learning objects.

### Usage recommendation

* **Unsupported filters.** Don't use catalogLabelIds, andOfOrTerms, or compositeMatch. They aren't supported.
* **Ratings scale.** The averageRating filter and filterableData use a 0–5 scale. The averageRating value in search results might not use the same scale.
* **Counts.** count can be larger than the number of items that the response returns. The API skips items that it can't parse.
* **Empty results.** An empty result isn't always proof that nothing matches. A lookup failure can produce an empty result with HTTP 200.
* **Fields that aren't populated.** Fields such as bannerImageUrl, catalogLabels, and the enrollment and completion deadlines on instances aren't currently returned. Don't build on them.
* **Environment segment.** env is part of the path, but it doesn't change which data the API returns.
* **Service URL and domains.** Use the **Search service URL** from the **Data delivery** section. Only the domains in **Allow listed domains** can call the endpoints from your front end.
