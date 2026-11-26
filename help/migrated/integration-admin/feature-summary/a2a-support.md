---
description: Connect your own AI assistants and agentic tools directly to Adobe Learning Manager's learner assistant capabilities using the open Agent2Agent (A2A) protocol.
jcr-language: en_us
title: A2A support
exl-id: 888e7b3c-f22c-433a-abc7-8a51890b77bd
contentowner: mmanuel
product_v2:
  - internal-label: Learning Manager
---

# Agent2Agent (A2A) support for Adobe Learning Manager

Adobe Learning Manager exposes a learner assistant agent, `almLearnerAssistant`, over the open A2A protocol. Any A2A-compatible client (including your own custom agents or supported third-party AI assistants) can discover its capabilities and call it directly, using your organization's existing Adobe Learning Manager OAuth credentials.

The agent can answer learning questions grounded in your organization's own catalog, build personalized multi-course learning paths, and guide learners through using Adobe Learning Manager — all through a standard, discoverable interface.

## What is A2A, and why does it matter here?

Agent2Agent (A2A) is an open, vendor-neutral protocol that lets independent AI agents discover each other's capabilities and communicate directly, without custom point-to-point integration work. Instead of building a bespoke connector for every AI assistant your organization uses, you integrate once against the A2A protocol — and any A2A-compatible client can then talk to Adobe Learning Manager's learner assistant.

This means your organization's own AI initiatives — internal assistants, agent orchestration platforms, or supported third-party tools — can offer learning-related help to your people without leaving the tools they already use.

## What your integration can do

Adobe Learning Manager's public agent card advertises three distinct skills. Each maps to a specialized capability behind the scenes, but is exposed to you as a single, consistent agent.


### Learning Q&A

answer_assistant

Answers factual, conceptual, and content-specific learning questions grounded in your organization's own Adobe Learning Manager catalog — courses, certifications, learning plans, and job aids. Can summarize a specific item or compare two side by side.

"What is the difference between the Agile Foundations course and the Scrum Master certification?"

### Personalized Learning Paths

learning_path_assistant

Runs a guided conversation to understand a learner's goal, target role, or skill gap, and produces a saved, structured, multi-course learning path — not just a one-off answer.

"Prepare me for a product manager role"

### How-To Guidance

knowledge_assistant

Step-by-step guidance for using Adobe Learning Manager itself as a learner — enrolling in courses, tracking progress, badges, and certificates. Sourced from official Experience League documentation.

"How do I enroll in a course in Adobe Learning Manager?"

## Getting started

1. Discover the agent card

   Fetch the public, unauthenticated agent card from your Adobe Learning Manager domain's well-known discovery path. It tells your A2A client the agent's name, skills, supported protocol versions, endpoint, and how to authenticate.

   `<your-alm-domain>` is the Adobe Learning Manager host your organization signs in to, for example `learningmanager.adobe.com` or a regional host such as `learningmanagereu.adobe.com`. Use the same host for the search API and take the A2A endpoint from the card rather than building it yourself.

   ```
   GET https://<your-alm-domain>/.well-known/agent-card.json
   Accept: application/json
   ```
2. Authenticate with your Adobe Learning Manager OAuth token

   Every call after discovery requires a valid Adobe Learning Manager access token in the `Authorization` header. The token must be issued *for the learner* the agent will act on behalf of. If your organization doesn't already have a token-issuing integration, see [Obtaining a learner access token](#obtain-token).

   ```
   Authorization: oauth <your-access-token>
   ```
3. Send a message

   POST a JSON-RPC request to the URL in the agent card's `supportedInterfaces`. The example below uses A2A 1.0 (`SendMessage`). Use `SendStreamingMessage` with `Accept: text/event-stream` to receive the answer incrementally. Legacy A2A 0.3 clients can keep using `message/send` / `message/stream` — see [Protocol versions](#versions).

   ```
   POST <endpoint from supportedInterfaces>
   Content-Type: application/json
   Accept: application/json
   A2A-Version: 1.0
   Authorization: oauth <your-access-token>

   {
     "jsonrpc": "2.0",
     "id": "<unique-request-id>",
     "method": "SendMessage",
     "params": {
       "message": {
         "messageId": "<unique-message-id>",
         "role": "ROLE_USER",
         "parts": [{ "text": "What courses are available on leadership?" }]
       }
     }
   }
   ```
4. Read the answer and keep the conversation going

   Join the agent's text in order (see [Reading streaming responses](#streaming)), show citations, and send follow-ups with the returned `contextId` (and `taskId` when the agent is waiting for input).

## Agent card, skills and extended card

The agent card at `/.well-known/agent-card.json` is public and does not require a token. Cache it, but refresh it periodically or whenever an advertised endpoint stops working, so endpoint and capability changes don't require a client release. Ignore fields you don't recognise.

| Field | What it contains |
| --- | --- |
| `name` | `almLearnerAssistant` |
| `supportedInterfaces[]` | One entry per protocol version, each with `url`, `protocolBinding` (`JSONRPC`) and `protocolVersion` (`1.0` and `0.3`). Both entries currently point to the same URL; pick the one matching your client's version. |
| `capabilities` | `streaming: true`, `extendedAgentCard: true`. Push notifications are not advertised. |
| `defaultInputModes` | `text/plain`, `application/json` (JSON is used for [learning-object references](#entities)) |
| `defaultOutputModes` | `text/plain` (structured data such as citations is delivered as JSON data parts) |
| `securitySchemes` / `securityRequirements` | HTTP `bearer` authentication with the Adobe Learning Manager access token — see [Authentication](#auth). The scheme currently also carries `bearerFormat: "JWT"`; Adobe Learning Manager access tokens are **opaque strings, not JWTs**, so don't decode or validate them as JWTs. |
| `skills[]` | The three skills below, each with `id`, `name`, `description`, `tags` and `examples`. The [extended card](#agent-card) lists the skills enabled for the signed-in learner's account. |

| Skill id | Name | Use it for |
| --- | --- | --- |
| `answer_assistant` | Answer Assistant | Learning questions grounded in your catalog; finding content by topic, skill or role; summarizing one learning object or comparing two or more. |
| `learning_path_assistant` | Learning Path Assistant | Multi-turn conversation that builds a personalized, multi-course learning path toward a goal or role. |
| `knowledge_assistant` | Knowledge Assistant | How to use Adobe Learning Manager *as a learner* (enrolling, progress, badges, certificates, navigation), sourced from Experience League. Not intended for admin, author, or manager tasks. |

**You don't pick the skill.** Every request goes to the same endpoint. The agent reads the learner's latest message and the conversation history and routes it to the right capability. Forward the learner's words exactly as entered — don't add routing instructions such as "send this to the learning path assistant".

### Public card vs. extended (authenticated) card

Because `capabilities.extendedAgentCard` is `true`, an authenticated client can call `GetExtendedAgentCard` (A2A 1.0) on the agent endpoint with the learner's token:

```
{ "jsonrpc": "2.0", "id": "<unique-request-id>", "method": "GetExtendedAgentCard", "params": {} }
```

|  | Public card | Extended card |
| --- | --- | --- |
| How to get it | `GET /.well-known/agent-card.json`, no token | `GetExtendedAgentCard` with the learner's access token |
| Skills listed | A generic description of what the learner assistant can do | Only the capabilities enabled for the learner's account |
| Use it for | Discovery before sign-in | Deciding which capabilities to offer once the learner has signed in |

The skill `id`, `name`, `description`, `tags` and `examples` in the extended card can differ from the public card, and they can differ between accounts. This is expected. After authentication, use the extended card and don't hard-code skill ids from the public card. Skills are informational either way: requests always go to the same endpoint and the agent does the routing.

## Authentication

| Property | Value |
| --- | --- |
| Header | `Authorization: oauth <access-token>` (recommended). `Authorization: Bearer <access-token>` is also accepted, matching the HTTP bearer scheme advertised in the agent card. |
| Token type | A **learner** (user-context) access token for the person using the assistant. The agent answers as that learner, using their catalog visibility, enrollments and saved learning paths. |
| Token format | Opaque string. Treat it as a secret and don't try to parse it (the agent card's `bearerFormat: "JWT"` hint does not apply). |
| Token source | An Adobe Learning Manager OAuth application in your account — see [Obtaining a learner access token](#obtain-token) |
| Who is the caller? | The account and learner are taken **only** from the access token. No account or user identifiers are needed in headers or in the request body, and any that are sent are ignored. |
| Discovery | `/.well-known/agent-card.json` needs no token. |

**Handling expired tokens.** Authentication failures return **HTTP 401**, not a JSON-RPC error. The response body depends on why the token was rejected:

| Situation | 401 body |
| --- | --- |
| No `Authorization` header, or a value that is not a well-formed token | HTML error page (`Content-Type: text/html`) |
| Well-formed token that is expired, revoked or unknown | JSON (`Content-Type: application/json`), for example `{"status":"UNAUTHORIZED","title":"Execution Error","source":{"info":"Invalid token", ...}}` |

The same applies to streaming requests: the 401 is returned as a normal HTTP response, not as a stream event. Base your logic on the status code alone: on any 401, refresh or re-obtain the token, then retry the request once. If the retry also returns 401, stop and ask the learner to sign in again. A 401 caused by a missing or malformed header won't be fixed by refreshing, so check how the header is built. Do not parse the body or depend on its fields, and do not rely on a `WWW-Authenticate` header being present.

Do not copy browser cookies, browser session credentials, or other browser-generated headers into an A2A integration, never hard-code tokens, and never write tokens to logs or put them in URLs. When a learner signs out or switches account, clear any cached extended card and conversation state for them.

### Obtaining a learner access token

The A2A endpoint uses the standard Adobe Learning Manager OAuth 2.0 authorization-code flow. All OAuth URLs use the same `<your-alm-domain>` as the agent card. Full details are in the [Developer Manual](https://experienceleague.adobe.com/en/docs/learning-manager/using/integration/developer-manual).

1. **Register an application.** An Integration Admin creates an application in Adobe Learning Manager (*Integration Admin → Applications → Register*) with your redirect URL and the scopes `learner:read` and `learner:write`. `learner:write` is needed for actions that change the learner's data, such as saving a personalized learning path. Note the `client_id` and `client_secret`.
2. **Send the learner to sign in.**

   ```
   GET https://<your-alm-domain>/oauth/o/authorize?client_id=<client_id>&redirect_uri=<redirect_uri>&state=<random>&scope=learner:read,learner:write&response_type=CODE
   ```

   After sign-in, the learner is redirected to `redirect_uri` with a `code`. Check that `state` matches.
3. **Exchange the code for tokens** (server side):

   ```
   curl -X POST 'https://<your-alm-domain>/oauth/token' \
     --data-urlencode 'client_id=<client_id>' \
     --data-urlencode 'client_secret=<client_secret>' \
     --data-urlencode 'code=<code>'
   ```

   The response contains `access_token`, `refresh_token` and `expires_in` (seconds). Store the refresh token securely for that learner.
4. **Refresh before or on expiry** (and on any HTTP 401 from the agent):

   ```
   curl -X POST 'https://<your-alm-domain>/oauth/token/refresh' \
     --data-urlencode 'client_id=<client_id>' \
     --data-urlencode 'client_secret=<client_secret>' \
     --data-urlencode 'refresh_token=<refresh_token>'
   ```

   Use `expires_in` from the response to schedule the next refresh rather than assuming a fixed lifetime. If refreshing fails, send the learner through sign-in again.

Keep `client_secret` and refresh tokens on your server. For quick testing only, an Integration Admin can generate a short-lived learner token from *Developer Resources → Access Tokens for Testing and Development*; don't use those tokens in production.

## Protocol versions (1.0 and 0.3)

The same endpoint serves both versions. The version is chosen by the `A2A-Version` request header: send `A2A-Version: 1.0` for A2A 1.0; requests without the header, or with `A2A-Version: 0.3`, are treated as A2A 0.3. Use one version consistently within a conversation. New integrations should use 1.0; support for 0.3 is provided for compatibility and may be withdrawn in a future release.

| Concept | A2A 1.0 recommended | A2A 0.3 (legacy) |
| --- | --- | --- |
| Version header | `A2A-Version: 1.0` | omit |
| Send (blocking) | `SendMessage` | `message/send` |
| Send (streaming) | `SendStreamingMessage` | `message/stream` |
| Get / cancel a task | `GetTask`, `CancelTask` | `tasks/get`, `tasks/cancel` |
| User role | `"role": "ROLE_USER"` | `"role": "user"` |
| Text part | `{"text": "..."}` | `{"kind": "text", "text": "..."}` |
| JSON data part | `{"data": {...}, "mediaType": "application/json"}` | `{"kind": "data", "data": {...}}` |
| Stream event wrapper | `result.task`, `result.statusUpdate`, `result.artifactUpdate` | `result.kind` = `task`, `status-update`, `artifact-update` |
| Task states | `TASK_STATE_WORKING`, `TASK_STATE_INPUT_REQUIRED`, `TASK_STATE_COMPLETED`, … | `working`, `input-required`, `completed`, … |
| Non-streaming response | Task in `result.task` | Task directly in `result`, with `"kind": "task"`; messages carry `"kind": "message"` |
| Extended agent card | `GetExtendedAgentCard` | `agent/getAuthenticatedExtendedCard` |
| End of turn | A status update whose state is `TASK_STATE_COMPLETED`, `TASK_STATE_INPUT_REQUIRED`, `TASK_STATE_FAILED`, `TASK_STATE_CANCELED` or `TASK_STATE_REJECTED`; then the stream closes | The status update with `"final": true` |

The rest of this page shows A2A 1.0 examples; apply the mapping above for 0.3.

## Sending requests

### Streaming request

```
curl --no-buffer '<endpoint from supportedInterfaces>' \
  --request POST \
  --header 'Authorization: oauth <access-token>' \
  --header 'Content-Type: application/json' \
  --header 'Accept: text/event-stream' \
  --header 'A2A-Version: 1.0' \
  --data-raw '{
    "jsonrpc": "2.0",
    "id": "<unique-request-id>",
    "method": "SendStreamingMessage",
    "params": {
      "message": {
        "messageId": "<unique-message-id>",
        "contextId": "<contextId from a previous turn, or omit>",
        "role": "ROLE_USER",
        "parts": [{ "text": "<learner message>" }]
      }
    }
  }'
```

### Non-streaming request

Use `"method": "SendMessage"` and `Accept: application/json`. The call returns once the turn has finished. Answers typically take 5–30 seconds, so set a client timeout of at least 120 seconds.

### Request fields

| Field | Required | Notes |
| --- | --- | --- |
| `id` | Yes | JSON-RPC request id. New value for every request. |
| `message.messageId` | Yes | New, unique value for every turn. |
| `message.role` | Yes | `ROLE_USER` |
| `message.parts` | Yes | One text part with the learner's message, plus an optional JSON data part for [learning-object references](#entities). Other part types (files, images, raw bytes) are rejected. |
| `message.contextId` | No | Omit on the first turn — the agent creates one and returns it. Send it on every follow-up. |
| `message.taskId` | No | Send it to answer a task that is waiting for input (`INPUT_REQUIRED`). Never send the id of a finished task. |
| `configuration` | No | Optional A2A 1.0 request configuration. `historyLength` limits the `history` returned (`0` returns none). `returnImmediately: true` makes `SendMessage` return straight away with a `TASK_STATE_WORKING` task, which you then poll with `GetTask`. `acceptedOutputModes` is ignored (output is always text plus JSON data parts). The 0.3 field `blocking` has no effect on 1.0 requests. |

## Conversations, tasks & task states

Work is processed as **tasks** (`taskId`) inside a **conversation** (`contextId`). A conversation can contain many tasks, and a task can span several turns while it waits for input. Both ids are returned in the first event of a streaming response, and in `result.task` for a non-streaming response.

| State | Meaning | What the client should do |
| --- | --- | --- |
| `TASK_STATE_WORKING` | The answer is being generated. | Keep reading the stream. |
| `TASK_STATE_COMPLETED` | The turn is done. | Show the answer. For a follow-up, send a new message with the same `contextId` and **no** `taskId`. |
| `TASK_STATE_INPUT_REQUIRED` | The agent asked the learner something and is waiting (typical in learning-path conversations). | Show the question. Send the learner's reply with the same `contextId` **and** the same `taskId`. |
| `TASK_STATE_FAILED` / `TASK_STATE_REJECTED` / `TASK_STATE_CANCELED` | The turn ended without an answer. | Show an error and let the learner retry. |
| Other states (e.g. `TASK_STATE_AUTH_REQUIRED`, `TASK_STATE_UNSPECIFIED`) | Not currently used by this agent. | If received, treat it as the end of the turn and show an error. |

Follow-ups that include only the `contextId` still keep the conversation history, but start a new task. `TASK_STATE_COMPLETED` is the end of one turn, not necessarily the end of a multi-turn conversation.

You can fetch a task later with `GetTask` (`{"id": "<taskId>"}`), which returns the task with its full `history` and `artifacts`. Add `"historyLength": 0` if you only need the current state: `history` is then empty or absent. Cancel a running task with `CancelTask` (`{"id": "<taskId>"}`); it returns the task with `TASK_STATE_CANCELED`.

**Response shape differs by method.** `GetTask` and `CancelTask` return the task *directly* in `result`. `SendMessage` wraps it in `result.task`:

```
// GetTask / CancelTask
{ "jsonrpc": "2.0", "id": "1",
  "result": { "id": "<taskId>", "contextId": "<contextId>", "status": { "state": "TASK_STATE_COMPLETED" }, "history": [ … ], "artifacts": [ … ] } }

// SendMessage
{ "jsonrpc": "2.0", "id": "1", "result": { "task": { "id": "<taskId>", … } } }
```

To build the answer from a `GetTask` result (for example after `returnImmediately: true`), follow [Reading non-streaming responses](#nonstreaming).

## Reading streaming responses

The response is Server-Sent Events. Each event is a line starting with `data:` containing one JSON-RPC response; events are separated by a blank line. Events may use `\r\n` line endings — handle both `\n\n` and `\r\n\r\n` as separators. Network reads can split or combine events, so buffer until a complete event has arrived, then parse its JSON.

In the abbreviated example below, long events are wrapped and `…` marks omitted content for readability. On the wire, each event is a single `data:` line containing complete JSON.

```
data: {"jsonrpc":"2.0","id":"1","result":{"task":{"id":"<taskId>","contextId":"<contextId>","status":{"state":"TASK_STATE_WORKING"}}}}

data: {"jsonrpc":"2.0","id":"1","result":{"statusUpdate":{"taskId":"<taskId>","contextId":"<contextId>",
       "status":{"state":"TASK_STATE_WORKING","message":{"messageId":"…","role":"ROLE_AGENT",
       "parts":[{"text":"The following"}],
       "metadata":{"isFullResponse":false,"respondingEntity":["…"]}}}}}}

data: {"jsonrpc":"2.0","id":"1","result":{"statusUpdate":{… "parts":[{"text":" courses are available"}] …}}}

data: {"jsonrpc":"2.0","id":"1","result":{"artifactUpdate":{"taskId":"<taskId>","artifact":{"artifactId":"…","name":"citations",
       "parts":[{"data":{"metadata":{"1":[{"lo_id":"1234567","lo_type":"course","lo_name":"…"}]}}}],
       "metadata":{"isFullResponse":false}}}}}

data: {"jsonrpc":"2.0","id":"1","result":{"statusUpdate":{"taskId":"<taskId>","contextId":"<contextId>",
       "status":{"state":"TASK_STATE_COMPLETED","timestamp":"…"}}}}
```

### Building the answer text

1. Each `statusUpdate` message carries a small **piece** of the answer (a few words). Append the `text` parts in arrival order.
2. **Skip text and structured frames in messages whose `metadata.isFullResponse` is `true`.** At the end of a turn the agent re-sends a consolidated copy of the answer; appending it would show the answer twice. (The copy can also be empty.)
3. **Always merge `citations` artifacts, including those with `isFullResponse: true`,** keyed by marker number. The consolidated copy repeats citations you may already have, and merging by key removes the duplicates. Some responses deliver citations *only* in the consolidated copy, so skipping it would lose them. See [Citations](#structured).
4. Some status updates have an empty `message` — ignore them.
5. Data parts with `"type": "reasoning"` are progress notes about what the agent is doing. Display `text` as a progress indicator, or ignore them; they are not part of the answer. Example: `{"type": "reasoning", "reasoningType": "thinking", "text": "Searching for the right courses…"}`. `reasoningType` is informational and new values may appear.
6. The turn ends with a status update in one of the end-of-turn states listed in [Protocol versions](#versions); the stream then closes.

## Reading non-streaming responses

`SendMessage` returns `result.task` once the turn is complete (abbreviated; fields such as `messageId` and `artifactId` are omitted and `…` marks omitted content):

```
{
  "jsonrpc": "2.0",
  "id": "1",
  "result": {
    "task": {
      "id": "<taskId>",
      "contextId": "<contextId>",
      "status": { "state": "TASK_STATE_COMPLETED", "timestamp": "…" },
      "history":   [ { "role": "ROLE_AGENT", "parts": [{ "text": "The following" }], "metadata": { "isFullResponse": false } },
                     { "role": "ROLE_AGENT", "parts": [{ "text": " courses are" }],  "metadata": { "isFullResponse": false } },
                     {},
                     … ],
      "artifacts": [ { "name": "citations", "parts": [ { "data": { "metadata": { "1": [ … ] } }, "mediaType": "application/json" } ],
                       "metadata": { "isFullResponse": true } } ]
    }
  }
}
```

The answer is **not** in `status.message`. Build it the same way as for streaming: join the `text` parts of the `ROLE_AGENT` entries in `history` in order, skipping entries with `metadata.isFullResponse: true` and empty entries (`history` can contain bare `{}` objects with no `role` or `parts`). Read citations from **every** `citations` artifact, merging by citation number. In non-streaming responses the citation artifacts typically all carry `isFullResponse: true`, so **do not skip them**, or the answer will have no sources.

**Multi-turn tasks.** When you reply to a task that is waiting for input (same `taskId`), the returned `history` still contains the agent messages from earlier turns of that task. The learner's own messages are not included. To show only the new answer, remember how many `history` entries the previous response for that task had, and process only the entries after that position.

## Citations & structured data

### Citations

Answer text contains markers such as `[^1]` or `[^8][^9]`. Each marker is resolved through an artifact named `citations`. Its data part maps the marker number to an **array** of sources (one marker can reference several sources). When streaming, a citation usually arrives twice: once as the answer streams and again in the consolidated copy (`isFullResponse: true`). In non-streaming responses it may appear *only* in the consolidated copy. Always process every `citations` artifact regardless of `isFullResponse`, keyed by marker number, so duplicates collapse and nothing is lost.

The source fields depend on what the answer is grounded in:

| Answer type | Source fields | How to display |
| --- | --- | --- |
| Catalog content (courses, learning programs, certifications, job aids) | `lo_id`, `lo_type`, `lo_name` | Show `lo_name`. For more details, call `GET /primeapi/v2/learningObjects/{lo_type}:{lo_id}` (for example `course:1234567`). Note that `lo_id` is a numeric string (for example `"1234567"`), while entity references use the prefixed form. |
| How-to guidance (Experience League) | `document_name`, `document_url`, `url`, `document_id` | Show `document_name`; link to `document_url` (fallback `url`). Either may be `null` — show the name without a link. |

```
{ "artifactUpdate": { "taskId": "<taskId>", "contextId": "<contextId>",
  "artifact": { "artifactId": "…", "name": "citations",
    "parts": [ { "data": { "metadata": {
      "1": [ { "lo_id": "1234567", "lo_type": "course", "lo_name": "Introduction to Data Analytics" } ]
    } } } ] } } }
```

Citation data parts may or may not carry `"mediaType": "application/json"`; identify them by the artifact name `citations`, not by `mediaType`. Treat any other fields in a citation as internal and don't display them.

### Structured frames

Besides text and citations, the agent can send structured frames as JSON data parts inside a status message or as named artifacts. Dispatch on the artifact `name` or on `data.type`, and keep text and frames in the order they arrive. Ignore types you don't recognise. Frames are also repeated in the consolidated `isFullResponse: true` copy at the end of a turn; skipping that copy, as for text, avoids showing them twice. (Citations are the exception — see above.)

| Type | Where | Purpose |
| --- | --- | --- |
| `citations` | artifact name | Sources for answer markers (above) |
| `reasoning` | data part in status message | Progress notes (optional to display): `{"type": "reasoning", "reasoningType": "…", "text": "…"}` |
| `TOPIC_TREE_CARD` | data part in status message | Proposed topics for a learning path, for the learner to confirm or change |
| `LEARNING_PATH` | data part in status message | The generated learning path |
| `PERSONALIZED_PATH_SAVED` | data part in status message | Confirmation that a path was saved |

## Asking about a specific learning object

To summarize, ask about, or compare specific learning objects, first identify them with the Adobe Learning Manager search API, then reference them in the message with placeholders `{1}`, `{2}`, … and a JSON data part that defines each placeholder.

### 1. Find the learning object

```
curl --get 'https://<your-alm-domain>/primeapi/v2/search' \
  --header 'Authorization: oauth <access-token>' \
  --data-urlencode 'query=<search text>' \
  --data-urlencode 'page[limit]=5' \
  --data-urlencode 'autoCompleteMode=true' \
  --data-urlencode 'sort=relevance' \
  --data-urlencode 'matchType=phrase' \
  --data-urlencode 'filter.loTypes=course,learningProgram,certification,jobAid' \
  --data-urlencode 'filter.ignoreEnhancedLP=false' \
  --data-urlencode 'filter.snippetTypes=courseName,lpName,certificationName,jobAidName' \
  --data-urlencode 'include=model.instances' \
  --data-urlencode 'persistSearchHistory=false' \
  --data-urlencode 'highlightResults=false'
```

Only `query` is required, and `include=model.instances` is needed to get `instanceId`. The other parameters are suggested settings for a learner-facing picker: `filter.loTypes`/`filter.snippetTypes` restrict results to the supported learning-object types and their names, `autoCompleteMode` and `matchType=phrase` tune matching for type-ahead, and `persistSearchHistory=false` keeps these lookups out of the learner's search history.

| Entity field | Take it from the search response | Example |
| --- | --- | --- |
| `loId` | `data[].relationships.model.data.id` (fallback `data[].id`) | `course:1234567` |
| `loType` | `data[].attributes.modelSubType` | `course` |
| `name` | `data[].attributes.name` | Introduction to Data Analytics |
| `instanceId` | Find the `included[]` entry with `type: "learningObject"` and the same `id` as `loId`. Its `relationships.instances.data[].id` values identify its instances. Look those ids up among the `included[]` entries with `type: "learningObjectInstance"`, and prefer the one with `isDefault: true` and `state: "Active"`. Recommended but optional: if there is no default active instance, use any active instance or omit `instanceId`; the agent still answers from the learning object. | `course:1234567_7654321` |

### 2. Reference it in the message

```
"message": {
  "messageId": "<unique-message-id>",
  "contextId": "<contextId, or omit>",
  "role": "ROLE_USER",
  "parts": [
    { "text": "Summarize {1}." },
    { "mediaType": "application/json",
      "data": { "entities": {
        "1": { "type": "LO", "loId": "course:1234567", "loType": "course",
               "instanceId": "course:1234567_7654321",
               "name": "Introduction to Data Analytics" } } } }
  ]
}
```

Every placeholder in the text must have a matching key in `entities`. Other examples: "What are the prerequisites for {1}?", "What will I learn after completing {1}?", "Explain <topic> from {1}.", "Create a revision plan based on {1}."

### 3. Compare two learning objects

Use one key per learning object in the same data part:

```
"parts": [
  { "text": "Which of {1} and {2} is more suitable if I want to learn advanced computer architecture?" },
  { "mediaType": "application/json",
    "data": { "entities": {
      "1": { "type": "LO", "loId": "<first loId>",  "loType": "<loType>", "instanceId": "<instanceId>", "name": "<name>" },
      "2": { "type": "LO", "loId": "<second loId>", "loType": "<loType>", "instanceId": "<instanceId>", "name": "<name>" } } } }
]
```

## Personalized learning path conversations

Start with a normal message such as "Create a personalized learning path to help me become a data engineer." No special parameter is needed. The conversation then runs over several turns:

1. **Goal discovery** — the agent asks about the learner's role, goal, timeframe, weekly time and prior experience. The turn ends in `INPUT_REQUIRED`.
2. **Topic confirmation** — the agent sends a `TOPIC_TREE_CARD`; the learner confirms it or asks for changes.
3. **Proficiency check** — the learner can take a short quiz, describe prior experience, or skip.
4. **Path review** — the agent sends a `LEARNING_PATH`, usually between an introductory text and a save/adjust prompt. The learner can ask questions, add/remove/replace/reorder courses, or change the goal.
5. **Save** — "Save this learning path." returns `PERSONALIZED_PATH_SAVED`. If saving fails (no usable content, saved-path limit reached, service unavailable) the agent explains why in text — display it.

For every learner reply: send it to the same endpoint, reuse the `contextId` (and the `taskId` while the state is `INPUT_REQUIRED`), use new `id`/`messageId` values, and forward the learner's words without rewriting them.

Typical learner replies during the conversation: "I am currently a software engineer and can spend five hours per week.", "I already know basic Python and SQL.", "These topics look good. Continue.", "Replace the second course with something focused on Apache Spark.", "Save this learning path."

```
{ "type": "TOPIC_TREE_CARD",
  "title": "Cloud Data Engineering Foundations",
  "topics": [ { "title": "ETL/ELT Architecture and Ingestion Patterns",
                "description": "…", "target_level": "Intermediate",
                "subtopics": [ { "title": "ETL vs ELT" }, { "title": "CDC patterns" } ] } ] }

{ "type": "LEARNING_PATH",
  "pathName": "…", "pathDescription": "…", "totalDurationSecs": 14400, "timeframe": "…",
  "courses": [ { "courseID": "…", "courseName": "…", "courseDescription": "…", "loDuration": 3600,
                 "thumbnailUrl": "…", "courseType": "…",
                 "modules": [ { "moduleId": "…", "moduleName": "…", "contentType": "…",
                               "loResourceType": "…", "resourceType": "…", "duration": 1200 } ] } ] }

{ "type": "PERSONALIZED_PATH_SAVED", "title": "…", "pathId": "…" }
```

Courses from outside the catalog can have a `null` `courseID` and include `externalUrl`, `externalProvider` and `channel`.

## Diagnostics: `respondingEntity`

Agent messages and artifacts carry `metadata.respondingEntity`, an array naming the internal capability that produced the response. It is useful in integration testing and telemetry to confirm that a question was routed as expected.

| Value you may see | Typical request |
| --- | --- |
| `yukonGenAiAgent` (citation artifacts may show `yukon_genai_agent`) | Questions about learning content; finding courses, certifications, learning plans or job aids by topic, skill or role; summarizing or comparing learning objects; questions sent with `entities` |
| `knowledgeAgent` | How-to questions about using Adobe Learning Manager |
| `plpAgent` | Learning path conversations |
| `orchestratoragent` | Greetings and general "what can you do" questions answered directly |

Treat it as diagnostic only: values can change and their spelling can vary between events in the same response (for example `yukonGenAiAgent` on messages but `yukon_genai_agent` on citation artifacts, or `knowledgeAgent` and `knowledgeagent`), so normalize before comparing (lowercase and remove `_`). It may be absent (don't reject an otherwise valid response because of that), and it must never be used for authorization or to route requests on the client side.

## Errors

Protocol errors are returned as a JSON-RPC `error` object with **HTTP 200**. When `error.data` contains a `google.rpc.ErrorInfo` entry, its `reason` is a stable, machine-readable code — prefer it over the message text.

This also applies to `SendStreamingMessage`: if the request is rejected (for example invalid params, or a message sent to a finished task), the response is a single JSON-RPC error with `Content-Type: application/json`, not an event stream. Check the response `Content-Type` before parsing it as Server-Sent Events.

```
{ "jsonrpc": "2.0", "id": "1",
  "error": { "code": -32001, "message": "Task not found",
    "data": [ { "@type": "type.googleapis.com/google.rpc.ErrorInfo",
                "reason": "TASK_NOT_FOUND", "domain": "a2a-protocol.org", "metadata": {} } ] } }
```

| Code | Reason | When |
| --- | --- | --- |
| HTTP 401 | — | Missing, malformed, expired or unknown token. The body is HTML for a missing or malformed token and JSON for an expired or unknown token (see [Authentication](#auth)). Use the status code only: check the header is present and well formed, refresh the token and retry once; if it fails again, ask the learner to sign in. |
| HTTP 429 | — | Too many requests. If a `Retry-After` header is present, wait that long; otherwise back off exponentially. Don't retry in a tight loop. |
| `-32601` | — | Unknown method name (check the method names for your protocol version). |
| `-32602` | `INVALID_PARAMS` | Invalid request, e.g. missing `message`. Field details are in `error.data`. |
| `-32001` | `TASK_NOT_FOUND` | `GetTask`/`CancelTask` for an unknown task. |
| `-32002` | `TASK_NOT_CANCELABLE` | Cancelling a task that has already finished. |
| `-32004` | `UNSUPPORTED_OPERATION` | Sending a message to a finished task (e.g. reusing the `taskId` of a completed turn). Send the follow-up with only the `contextId`. |
| `-32005` | `CONTENT_TYPE_NOT_SUPPORTED` | Unsupported part type, e.g. a file or image part. |
| `-32009` | `VERSION_NOT_SUPPORTED` | `A2A-Version` header set to a version other than `1.0` or `0.3`, or a 1.0-only method (such as `GetExtendedAgentCard`) called as 0.3. |

The codes above apply to A2A 1.0 requests. A2A 0.3 requests can receive a generic `-32603` for some of these cases (for example, cancelling a finished task).

If the agent itself cannot complete an answer (for example, a dependent service is temporarily unavailable), it usually replies with an explanatory text message rather than an error — display it to the learner.

## Limits & unsupported features

| Topic | Details |
| --- | --- |
| Rate limiting | Requests are rate limited per learner. Exact limits are not published and may change; design for a single interactive learner (one request at a time, waiting for each answer) and handle HTTP 429 as described in [Errors](#errors). |
| Response time | Typically 5–30 seconds; learning-path steps can take longer. Use a client timeout of at least 120 seconds. |
| Input | Text, plus JSON data parts for learning-object references. File, image and raw-byte parts are not supported. |
| Transport | JSON-RPC over HTTPS only. REST and gRPC bindings are not offered. |
| Push notifications | Not supported. Use streaming, or `GetTask` to check a task later. |
| Scope | Learner use cases only. How-to guidance covers using Adobe Learning Manager as a learner, not admin, author or manager tasks. |

## Protocol & technical reference

| Capability | Details |
| --- | --- |
| Public agent | `almLearnerAssistant` |
| Protocol versions | A2A 1.0 (current, `A2A-Version: 1.0`). Legacy 0.3-style calls are also accepted for compatibility with older A2A clients. |
| Transport | JSON-RPC 2.0 over HTTPS |
| Methods (1.0) | `SendMessage`, `SendStreamingMessage`, `GetTask`, `CancelTask`, `GetExtendedAgentCard` |
| Streaming | Supported via `SendStreamingMessage` (1.0) or `message/stream` (0.3) — responses are delivered incrementally as they're generated |
| Input format | `text/plain`, `application/json` |
| Output format | `text/plain`, with structured data in JSON data parts and artifacts |
| Authentication | Adobe Learning Manager OAuth access token (`Authorization: oauth <token>`) |
| Provider | Adobe |

## Client implementation checklist

1. Fetch `/.well-known/agent-card.json` and use the endpoint in `supportedInterfaces` for your protocol version; don't hard-code it. After sign-in, call `GetExtendedAgentCard` to see the capabilities enabled for the learner's account.
2. Send `Authorization: oauth <token>`; on HTTP 401 refresh the token and retry once, then ask the learner to sign in. Never hard-code or log tokens, put them in URLs, or copy browser cookies.
3. Send `A2A-Version: 1.0` and use 1.0 method names and message format (or 0.3 consistently).
4. Generate a new `id` and `messageId` for every request.
5. Omit `contextId` on the first turn; reuse the returned one for follow-ups. Add `taskId` only when replying to `INPUT_REQUIRED`.
6. Parse each SSE `data:` event independently; accept `\r\n` line endings.
7. Append answer text pieces in order and skip text and frames with `isFullResponse: true`.
8. Resolve `[^n]` markers through **every** `citations` artifact (including `isFullResponse: true` ones), keyed by marker number; support both learning-object and document citations.
9. Use a learner access token from your OAuth application, refresh it with the refresh token, and treat it as opaque (not a JWT).
10. Read the task from `result.task` for `SendMessage`, but directly from `result` for `GetTask`/`CancelTask`.
11. Dispatch structured frames by artifact name or `data.type`; keep their order; ignore unknown types.
12. Treat `TASK_STATE_COMPLETED`, `TASK_STATE_INPUT_REQUIRED`, `TASK_STATE_FAILED`, `TASK_STATE_CANCELED` and `TASK_STATE_REJECTED` as the end of a turn (0.3: `"final": true`).
13. Handle errors by the ErrorInfo `reason` when present, otherwise by `error.code`; back off on HTTP 429; use a timeout of at least 120 seconds.
14. Forward the learner's words unchanged; don't add routing instructions or client-side routing.
15. Use `respondingEntity` for diagnostics only.

## Browser-based clients

The A2A endpoint does not support cross-origin (CORS) requests from web pages. Call it from your server or another back-end component, and keep access tokens on the server side rather than in browser code.

For questions about your integration, contact your Adobe Learning Manager account team.
