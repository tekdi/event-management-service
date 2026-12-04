# API reference — event

> **Repository:** `tekdi/event-management-service` · **Branch:** `main` · **Commit:** `8cac78c` · **Documented:** 2026-12-04
>
> **Purpose:** Endpoint reference for the `event` module, generated from controller and DTO source with the TypeScript compiler API. Response payloads are documented only as far as the code shows; see [error-handling.md](../../error-handling.md).
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

## `POST /event-service/event/v1/create`

- **Handler:** `EventController.create()` — [`src/modules/event/event.controller.ts:58`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/event.controller.ts#L58)
- **Login check in this service:** `@GetUserId()` requires an `Authorization: Bearer …` header and **decodes** it to read `sub` (the user ID). The signature is **not verified** (`jwt-decode`), so this is identification, not authentication **[Confirmed]**
- **Role check:** none in this service (the permission middleware is commented out in `src/app.module.ts`) **[Confirmed]**
- **Reachable through shiksha-middleware (`main`):** yes — the front door verifies the login token before forwarding **[Confirmed]**
- **Request validation:** a route-level `ValidationPipe({ transform: true })` **[Confirmed]**
- **Delegates to:** `eventService.createEvent()`
- **Note:** Also runs `DateValidationPipe`, `RegistrationDateValidationPipe`, `RecurringEndDateValidationPipe` and `AttendeesValidationPipe` — rules in [event-creation-and-recurrence](../../../business-logic/event-creation-and-recurrence.md).
- **Response body:** standard envelope (`id, ver, ts, params, responseCode, result`); the `result` shape needs verification against a running environment.

**Request body**

**`CreateEventDto`** — [`src/modules/event/dto/create-event.dto.ts:158`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/dto/create-event.dto.ts#L158)

| Field | Type | Required* | Validation decorators |
|---|---|---|---|
| `title` | `string` | Yes | `IsString`, `IsNotEmpty` |
| `shortDescription` | `string` | Yes | `IsString` |
| `description` | `string` | Yes | `IsString` |
| `eventType` | `string` | Yes | `IsEnum(EventTypes, { message: 'Event Type must be one of: online, offline', })`, `IsString`, `IsNotEmpty` |
| `isRestricted` | `boolean` | Yes | `IsBoolean` |
| `autoEnroll` | `boolean` | Not validated | _none_ |
| `startDatetime` | `string` | Yes | `Validate(EndsWithZConstraint)`, `IsDateString({ strict: true, strictSeparator: true })` |
| `endDatetime` | `string` | Yes | `Validate(EndsWithZConstraint)`, `IsDateString({ strict: true, strictSeparator: true })` |
| `location` | `string` | Conditional | `ValidateIf((o) => o.eventType === EventTypes.offline)`, `IsString`, `IsNotEmpty` |
| `longitude` | `number` | No | `ValidateIf((o) => o.eventType === EventTypes.offline)`, `IsLongitude` |
| `latitude` | `number` | No | `ValidateIf((o) => o.eventType === EventTypes.offline)`, `IsLatitude` |
| `onlineProvider` | `string` | Conditional | `ValidateIf((o) => o.eventType === EventTypes.online)`, `IsString`, `IsNotEmpty`, `IsIn(['Zoom', 'GoogleMeet'])` |
| `isMeetingNew` | `boolean` | Conditional | `ValidateIf((o) => o.eventType === EventTypes.online)`, `IsNotEmpty` |
| `meetingDetails` | `MeetingDetails` | Conditional | `IsObject`, `ValidateIf((o) => o.isMeetingNew === false)`, `ValidateIf((o) => o.eventType === 'online')`, `ValidateNested({ each: true })` |
| `maxAttendees` | `number` | No | `IsInt`, `Min(0)` |
| `attendees` | `string[]` | No | `IsArray`, `ArrayMaxSize(200)`, `IsUUID('4', { each: true })` |
| `recordings` | `any` | No | `IsObject` |
| `status` | `string` | Yes | `IsEnum(['live'], { //, 'draft', 'archived'], { // TODO: message: 'Status must)`, `IsString`, `IsNotEmpty` |
| `createdBy` | `string` | Not validated | _none_ |
| `updatedBy` | `string` | Not validated | _none_ |
| `idealTime` | `number` | No | _none_ |
| `registrationStartDate` | `string` | No | `ValidateIf((o) => o.isRestricted === false)`, `Validate(EndsWithZConstraint)`, `IsDateString({ strict: true, strictSeparator: true })` |
| `registrationEndDate` | `string` | No | `ValidateIf((o) => o.isRestricted === false)`, `Validate(EndsWithZConstraint)`, `IsDateString({ strict: true, strictSeparator: true })` |
| `isRecurring` | `boolean` | Yes | `IsBoolean` |
| `recurrencePattern` | `RecurrencePatternDto` | Conditional | `IsObject`, `ValidateIf((o) => o.isRecurring === true)`, `ValidateNested({ each: true })` |
| `metaData` | `any` | No | `IsObject` |
| `erMetaData` | `any` | No | `IsObject` |

\* **Yes** = a validator rejects a missing value · **Conditional** = checked only when the `ValidateIf` condition holds · **No** = optional · **Not validated** = no decorators, accepted as sent. There is **no global `ValidationPipe`** (`src/main.ts`); validation runs only where a route declares one, and none of them sets `whitelist`, so undeclared properties pass through.

**`RecurrencePatternDto`** — [`src/modules/event/dto/create-event.dto.ts:92`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/dto/create-event.dto.ts#L92)

| Field | Type | Required* | Validation decorators |
|---|---|---|---|
| `frequency` | `string` | Yes | `IsEnum(Frequency, { message: 'Frequency must be one of: daily, weekly', })`, `IsNotEmpty` |
| `interval` | `number` | Yes | `IsInt`, `Min(1)` |
| `daysOfWeek` | `number[]` | Conditional | `ValidateIf((o) => o.frequency === 'weekly')`, `IsArray`, `IsInt({ each: true })`, `ArrayMinSize(1)` |
| `recurringStartDate` | `string` | Yes | `Validate(EndsWithZConstraint)`, `IsDateString({ strict: true, strictSeparator: true })` |
| `endCondition` | `EndCondition` | Yes | `IsObject`, `ValidateNested` |

**`EndCondition`** — [`src/modules/event/dto/create-event.dto.ts:70`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/dto/create-event.dto.ts#L70)

| Field | Type | Required* | Validation decorators |
|---|---|---|---|
| `type` | `EndConditionType` | Yes | `IsString`, `IsNotEmpty` |
| `value` | `string` | Conditional | `ValidateIf((o) => o.type === 'endDate')`, `Validate(EndsWithZConstraint)`, `IsDateString({ strict: true, strictSeparator: true })`, `IsNotEmpty` |

## `POST /event-service/event/v1/list`

- **Handler:** `EventController.findAll()` — [`src/modules/event/event.controller.ts:87`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/event.controller.ts#L87)
- **Login check in this service:** `@GetUserId()` requires an `Authorization: Bearer …` header and **decodes** it to read `sub` (the user ID). The signature is **not verified** (`jwt-decode`), so this is identification, not authentication **[Confirmed]**
- **Role check:** none in this service (the permission middleware is commented out in `src/app.module.ts`) **[Confirmed]**
- **Reachable through shiksha-middleware (`main`):** yes — the front door verifies the login token before forwarding **[Confirmed]**
- **Request validation:** a route-level `ValidationPipe({ transform: true })` **[Confirmed]**
- **Delegates to:** `eventService.getEvents()`
- **Note:** Search values are pasted into the SQL text — see TD-EVT-01. No results → **404**, not an empty list.
- **Response body:** standard envelope (`id, ver, ts, params, responseCode, result`); the `result` shape needs verification against a running environment.

**Request body**

**`SearchFilterDto`** — [`src/modules/event/dto/search-event.dto.ts:101`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/dto/search-event.dto.ts#L101)

| Field | Type | Required* | Validation decorators |
|---|---|---|---|
| `limit` | `number` | Not validated | _none_ |
| `offset` | `number` | Not validated | _none_ |
| `filters` | `FilterDto` | Nested only | `ValidateNested({ each: true })` |

\* **Yes** = a validator rejects a missing value · **Conditional** = checked only when the `ValidateIf` condition holds · **No** = optional · **Not validated** = no decorators, accepted as sent. There is **no global `ValidationPipe`** (`src/main.ts`); validation runs only where a route declares one, and none of them sets `whitelist`, so undeclared properties pass through.

**`FilterDto`** — [`src/modules/event/dto/search-event.dto.ts:32`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/dto/search-event.dto.ts#L32)

| Field | Type | Required* | Validation decorators |
|---|---|---|---|
| `date` | `DateRangeDto` | No | `ValidateNested` |
| `startDate` | `DateRangeDto` | No | `ValidateNested` |
| `endDate` | `DateRangeDto` | No | `ValidateNested` |
| `status` | `string[]` | No | `IsEnum(['live', 'draft', 'inActive', 'archived'], { each: true, message: 'Sta)` |
| `eventType` | `string[]` | No | `IsEnum(['online', 'offline'], { each: true, message: 'Event Type must be one )` |
| `title` | `string` | No | `IsString` |
| `cohortIds` | `string[]` | No | `IsArray`, `IsUUID('4', { each: true })` |
| `createdBy` | `string` | No | `IsUUID('4')` |

**`DateRangeDto`** — [`src/modules/event/dto/search-event.dto.ts:14`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/dto/search-event.dto.ts#L14)

| Field | Type | Required* | Validation decorators |
|---|---|---|---|
| `after` | `string` | No | `IsDateString` |
| `before` | `string` | No | `IsDateString` |

## `PATCH /event-service/event/v1/:id`

- **Handler:** `EventController.updateEvent()` — [`src/modules/event/event.controller.ts:110`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/event.controller.ts#L110)
- **Login check in this service:** `@GetUserId()` requires an `Authorization: Bearer …` header and **decodes** it to read `sub` (the user ID). The signature is **not verified** (`jwt-decode`), so this is identification, not authentication **[Confirmed]**
- **Role check:** none in this service (the permission middleware is commented out in `src/app.module.ts`) **[Confirmed]**
- **Reachable through shiksha-middleware (`main`):** yes — the front door verifies the login token before forwarding **[Confirmed]**
- **Request validation:** a route-level `ValidationPipe({ transform: true })` **[Confirmed]**
- **Path parameters:** `id`
- **Delegates to:** `eventService.updateEvent()`
- **Note:** `:id` is an **event repetition ID** (one dated occurrence), not an event ID.
- **Response body:** standard envelope (`id, ver, ts, params, responseCode, result`); the `result` shape needs verification against a running environment.

**Request body**

**`UpdateEventDto`** — [`src/modules/event/dto/update-event.dto.ts:28`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/dto/update-event.dto.ts#L28)

| Field | Type | Required* | Validation decorators |
|---|---|---|---|
| `status` | `string` | No | `IsEnum(['live', 'draft', 'archived'], { message: 'Status must be one of: live)`, `IsString`, `IsNotEmpty` |
| `startTime` | `string` | No | `IsString` |
| `title` | `string` | No | `IsString`, `IsNotEmpty` |
| `isMainEvent` | `boolean` | Yes | `IsBoolean` |
| `onlineDetails` | `MeetingDetailsDto` | No | `IsObject`, `ValidateIf((o) => o.onlineProvider != undefined)`, `ValidateNested` |
| `erMetaData` | `any` | No | `IsObject` |
| `metadata` | `any` | No | `IsObject` |
| `startDatetime` | `string` | Conditional | `ValidateIf((o) => o.endDatetime !== undefined)`, `IsDateString` |
| `endDatetime` | `string` | Conditional | `ValidateIf((o) => o.startDatetime !== undefined)`, `IsDateString` |
| `location` | `string` | No | `IsString`, `IsNotEmpty` |
| `longitude` | `number` | Conditional | `ValidateIf((o) => o.latitude !== undefined)`, `IsLongitude` |
| `latitude` | `number` | Conditional | `ValidateIf((o) => o.longitude !== undefined)`, `IsLatitude` |
| `recurrencePattern` | `RecurrencePatternDto` | No | `IsObject`, `ValidateNested({ each: true })` |
| `onlineProvider` | `string` | No | `IsString`, `IsNotEmpty`, `IsIn(['Zoom', 'GoogleMeet'])` |
| `updatedBy` | `string` | Not validated | _none_ |
| `updateAt` | `Date` | No | _none_ |
| `isRecurring` | `boolean` | Not validated | _none_ |
| `validateFields` | `any` | No | `ValidateIf((o) => !o.title && !o.status && !o.onlineDetails && !o.location && !o.)`, `IsNotEmpty({ message: 'If isMainEvent is provided, at least one of title or statu)` |

\* **Yes** = a validator rejects a missing value · **Conditional** = checked only when the `ValidateIf` condition holds · **No** = optional · **Not validated** = no decorators, accepted as sent. There is **no global `ValidationPipe`** (`src/main.ts`); validation runs only where a route declares one, and none of them sets `whitelist`, so undeclared properties pass through.

**`MeetingDetailsDto`** — [`src/modules/event/dto/create-event.dto.ts:33`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/dto/create-event.dto.ts#L33)

| Field | Type | Required* | Validation decorators |
|---|---|---|---|
| `onlineProvider` | `string` | Not validated | _none_ |
| `id` | `string` | No | `IsString` |
| `url` | `string` | Yes | `IsString`, `IsNotEmpty`, `Validate(UrlWithProviderValidator)` |
| `password` | `string` | No | `IsString` |
| `providerGenerated` | `boolean` | Not validated | _none_ |
| `attendanceMarked` | `boolean` | Not validated | _none_ |

**`RecurrencePatternDto`** — [`src/modules/event/dto/create-event.dto.ts:92`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/dto/create-event.dto.ts#L92)

| Field | Type | Required* | Validation decorators |
|---|---|---|---|
| `frequency` | `string` | Yes | `IsEnum(Frequency, { message: 'Frequency must be one of: daily, weekly', })`, `IsNotEmpty` |
| `interval` | `number` | Yes | `IsInt`, `Min(1)` |
| `daysOfWeek` | `number[]` | Conditional | `ValidateIf((o) => o.frequency === 'weekly')`, `IsArray`, `IsInt({ each: true })`, `ArrayMinSize(1)` |
| `recurringStartDate` | `string` | Yes | `Validate(EndsWithZConstraint)`, `IsDateString({ strict: true, strictSeparator: true })` |
| `endCondition` | `EndCondition` | Yes | `IsObject`, `ValidateNested` |

**`EndCondition`** — [`src/modules/event/dto/create-event.dto.ts:70`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/dto/create-event.dto.ts#L70)

| Field | Type | Required* | Validation decorators |
|---|---|---|---|
| `type` | `EndConditionType` | Yes | `IsString`, `IsNotEmpty` |
| `value` | `string` | Conditional | `ValidateIf((o) => o.type === 'endDate')`, `Validate(EndsWithZConstraint)`, `IsDateString({ strict: true, strictSeparator: true })`, `IsNotEmpty` |

