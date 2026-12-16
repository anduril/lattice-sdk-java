# Changelog

## [6.6.0] - 2026-12-14
### Added
- **`TaskCreation.suppressDelivery`** — new optional field and builder methods that store a task as `STATUS_SENT` without delivering it, for reporting a task the assignee already holds; it requires an assignee and cannot be combined with `isExecutedElsewhere`.
- **`Mode5.mode5Nationality`** — new optional field that exposes the nationality or alliance from a Mode 5 interrogation response, which together with the platform ID uniquely identifies an asset, backed by the new `Mode5Mode5Nationality` enum (countries plus NATO, United Nations and International Red Cross, with a `Visitor<T>` interface and an `UNKNOWN` fallback).
- **`InsufficientStorageError`** — new typed exception with an `Error` body, thrown by `getObject` on HTTP 507 when the requested object exceeds the node's object size limit.
- **`ClientOptions.headersWithoutToken`** — new method that returns the resolved request headers without the `Authorization` header, alongside a new protected `usesTokenAuth()` hook on `LatticeBuilder` and `AsyncLatticeBuilder` that reports whether the builder authenticates with a bearer token.

### Changed
- **`RawOauthClient` / `AsyncRawOauthClient`** — token requests no longer send the existing bearer token header.
- **`BasePage.hasNext()` / `SyncPagingIterable`** — `hasNext()` no longer returns `false` for empty pages, and iteration now skips empty pages that are followed by pages with items.
- **`getObject` / `uploadObject`** — documentation now states that node object size limits default to 1 GiB and can be configured up to 100 GiB, with oversized uploads returning HTTP 413 and oversized pulls returning HTTP 507.
- **Jackson dependencies** — bumped to 2.18.12.

## [6.5.0] - 2026-11-09
### Added
- **`retryOnStatusCodes`** — new option on `LatticeBuilder`, `AsyncLatticeBuilder`, their authenticated builders, and `ClientOptions.Builder` that limits automatic retries to the given HTTP status codes instead of the default 408, 429 and 5xx.
- **`retryDelays`** — new option on the same builders that sets an explicit `List<Duration>` retry schedule, where the list size replaces `maxRetries` and exponential backoff, delays are applied without jitter, and `Retry-After` / `X-RateLimit-Reset` headers still take precedence.
- **`RetryInterceptor`** — new constructor overloads accepting `Optional<Set<Integer>>` retry status codes and an `Optional<List<Duration>>` retry schedule.
- **`CameraConfiguration`** — new type with an optional `zoomPercentage` field (0 fully zoomed out to 100 fully zoomed in), exposed through the new optional `Sensor.cameraConfiguration` field for camera sensors.

### Changed
- **Custom `OkHttpClient`** — when a custom HTTP client is supplied, any existing `RetryInterceptor` on it is now rebuilt with the configured retry settings.
- **`CreateIngressStreamRequest.ingressId`** — documentation now specifies that only letters, digits, `.`, `_`, `-` and `/` are allowed.

## [6.4.0] - 2026-10-30
### Added
- **`sendManualControlFrame`** — new method on `TasksClient`, `AsyncTasksClient`, and their raw variants that sends a single manual control frame (e.g. joystick input) to the agent executing a task in `STATUS_EXECUTING`.
- **`ManualControlFrameRequest`** — new request type for manual control frames with a required `sessionEpochMicros` session identifier, an optional `sequence` number for detecting out-of-order delivery, and an optional `specification` payload passed through to the agent.
- **`ConflictError`** — new exception thrown for HTTP 409 responses that exposes a typed `Error` body, such as when a manual control frame is rejected for a stale session epoch.

### Changed
- **`ManualControlFrame` / `ManualControlFrameEvent`** — documentation for `epochMicros` and `sequence` now describes them in terms of control sessions rather than streams.

## [6.3.0] - 2026-10-27
### Added
- **`maxConcurrentRequests`** — new option on `LatticeBuilder`, `AsyncLatticeBuilder`, and `ClientOptions.Builder` that caps in-flight requests across sync and async clients, holding each slot until the response body is closed and bounding the wait by the call timeout.
- **`ConcurrencyLimitingInterceptor`** — new OkHttp interceptor that enforces the concurrency cap, releases each permit when the response body is closed, and honors call cancellation and timeouts while waiting.
- **`setConcurrencyLimit`** — new protected builder hook that lets subclasses customize how the concurrency limit is applied.
- **`PathSegments.validate`** — new utility that rejects `.` and `..` path parameter values so requests cannot be redirected to unintended endpoints.
- **`TaskStatus.endTime`** — new optional field recording when a task finished execution.

### Changed
- **Path parameters** — IDs and paths passed to the entities, objects, tasks, and video clients (e.g. `entityId`, `objectPath`, `taskId`) are now validated before being added to request URLs, and `.` or `..` values are rejected.

## [6.2.0] - 2026-10-16
### Added
- **`AutoCloseable`** — `Lattice`, `AsyncLattice`, and `ClientOptions` now implement resource cleanup via `close()`, releasing WebSocket connections and SDK-owned OkHttp dispatchers/HTTP clients.
- **`RequestOptions` body properties** — new `addBodyProperty`/`bodyProperties` builder methods plus the `BodyProperties` utility merge extra properties into JSON and form-urlencoded request bodies.
- **SSE event discrimination** — `Stream.fromSseWithEventDiscrimination` and `SseEventParser.parseEventLevelUnion()` now support event-level discrimination over envelope events.
- **`RetryInterceptor.newAsyncCall`** — schedules retries off OkHttp's dispatcher threads for immediate cancellation response without holding dispatcher slots.
- **`lastUpdateTime`** — optional field added to `TaskStatus` recording when the task status last changed.

### Changed
- **Async operations** — cancelling a returned `CompletableFuture` now cancels the underlying HTTP call across all clients.
- **`RequestOptions` body properties** — request bodies (including form-encoded and `DELETE` requests) now merge additional body properties supplied via `RequestOptions`.
- **`additionalProperties`** — JSON deserialization no longer captures known request/response fields into `additionalProperties`.
- **Async retries** — asynchronous requests now honor retry behavior via the retry interceptor.
- **Pagination** — `hasNext` now treats an empty starting-after token as the end of results.

### Fixed
- **Retry and SSE handling** — retried responses are buffered to stay usable, call timeouts apply per-attempt, and `LogLevel.fromString`/header redaction use `Locale.ROOT` for locale-independent casing.

## [6.1.0] - 2026-09-15

### Added
- **`ExecutionConstraints`** — new type with `startAfter` and `completeBefore` fields describing when an agent may execute a delivered task.
- **`executionConstraints`** — optional field added to `TaskCreation` and `Task` for agent-side execution scheduling constraints.

### Changed
- **Documentation** — field references updated to camelCase naming (`nextPageToken`, `ingressId`, `pageSize`, `mpegTs`, `sessionId`) in Javadoc and reference docs.

## [6.0.0] - 2026-09-04

### Breaking Changes
- **`VideoClient`** and **`AsyncVideoClient`** — all egress/ingress stream operations (`listEgressStreams`, `createEgressStream`, `getEgressStream`, `deleteEgressStream` and ingress equivalents) removed with no replacement; migrate off these clients.
- **`client.video().video()`** — nested accessor removed; call stream methods directly, e.g. `client.video().listEgressStreams()`.
- **Video request types**, **`RawVideoClient`** — moved from `com.anduril.resources.video.video` and `.video.requests` to `com.anduril.resources.video` and `.requests`; update imports.

### Added
- **`withRawResponse()`** — added on `VideoClient` and `AsyncVideoClient` to return a raw client exposing HTTP metadata such as headers.

## [5.24.0] - 2026-09-03

**Added**

- video() accessor on Lattice and AsyncLattice returning VideoClient/AsyncVideoClient for video stream management.
- Video clients — new VideoClient, AsyncVideoClient, RawVideoClient, and AsyncRawVideoClient for managing live video ingress and egress streams, with synchronous, CompletableFuture, and raw LatticeHttpResponse variants.
- Ingress and egress stream operations — list, create, get, and delete methods for both ingress and egress streams, each with request and RequestOptions overloads.
- Stream types and settings — IngressStream, EgressStream, request/response wrappers, the IngressStreamStatus lifecycle enum, and transport types (RtspIngress, SrtIngress, MpegTsIngress, RtspSettings, SrtSettings with optional AES passphrase, etc.).
- Error and status types — video error types (BadRequestError, UnauthorizedError, NotFoundError, ConflictError, and more) plus GoogleRpcStatus and GoogleProtobufAny for error payloads.

## [5.23.2] - 2026-08-24

## [5.23.1] - 2026-08-21

## [5.23.0] - 2026-08-12

## [5.22.0] - 2026-07-29

## [5.21.0] - 2026-07-22

## [5.20.0] - 2026-07-21
### Added
- **`Entity.getKinematics()`** and **`Entity.Builder.kinematics()`** — supply higher-granularity kinematics data, preferred for Track Entities over `location`/`locationUncertainty`.
- **`Kinematics`**, **`KinematicsGeodetic`**, and **`KinematicsGeocentric`** — new types conveying location, velocity, acceleration, attitude, and measurement time in geodetic and geocentric (ECEF) reference frames.
- **`LocationGeodetic`** and **`LocationGeocentricEcef`** — new types for WGS84 geodetic and Earth-centered Earth-fixed coordinates.
- **`Altitude`** and datum-specific altitude types (above ground level, mean sea level EGM96/pressure, sea floor, standard datum plane, WGS84 ellipsoid, below sea surface) — represent altitude across multiple reference datums.
- **`AltitudeProvenance`**, **`AltitudeProvenanceSourceType`**, **`TMat3`**, and **`Vec3`** — describe altitude sourcing (barometer, GNSS, sonar, etc.) plus supporting 3D vector and 3x3 covariance matrix types.

## [5.19.0] - 2026-07-16

