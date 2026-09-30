# HCCSS Penetration Test Fix: Database-Backed Single Active Session Per User

## 1\. Application Context

Implement this feature in the existing HCCSS application using the
following technology stack:

* **Framework:** Spring MVC
* **View:** JSP
* **JDK:** 21
* **Database:** `hccss-db\_ebiz-iaas`
* **Session table:** `db\_ebiz..tccs\_session` (confirm the actual
database/schema/table naming convention before implementation)

Before making changes, inspect the existing login authentication flow,
Spring MVC configuration, session management, database access layer,
logout process, and JSP conventions. Reuse existing project patterns and
avoid unnecessary dependencies or breaking existing functionality.

Do not assume Spring Security, JPA, Hibernate, or a particular JDBC
framework is present unless confirmed by the codebase.

## 2\. Objective

Enforce **no more than one active authenticated login session per user
account**, with session ownership tracked in the database.

The policy applies across independent login sessions, browsers, and
devices. Multiple tabs and windows that share the same authenticated
HTTP session are allowed and must continue to work normally.

Requirements:

1. Allow multiple tabs sharing the same authenticated browser session.
2. Allow multiple windows sharing the same authenticated browser
session cookie.
3. Detect an independent login when the user authenticates from another
browser, device, or session.
4. When an existing active session is detected, ask the user to confirm
before replacing it.
5. If the new login is confirmed, invalidate the old session and
activate the new one.
6. Notify the old session on its next request that a new login was
detected and that the old session has been disabled.
7. Enforce session validity server-side before protected business logic
executes.
8. Ensure concurrent login attempts cannot leave more than one session
authorized for the same user.

**Do not implement single-tab or single-window restrictions. Do not add
tab identifiers, tab ownership, or tab heartbeats.** Tabs sharing the
same valid HTTP session are the same login session.

## 3\. Database Design

Create a table named `tccs\_session` in the `hccss-db\_ebiz-iaas`
database, following existing database naming conventions. Confirm the
exact database and schema naming before generating or applying DDL.

The table must support, at minimum, these logical fields:

* `session\_id`: Unique application session identifier or securely
stored session token.
* `user\_id`: Authenticated user identifier from the trusted
server-side authentication process.
* `session\_status`: Status such as `ACTIVE`, `REPLACED`, `LOGGED\_OUT`,
or `EXPIRED`.
* `login\_time`: Login timestamp.
* `last\_access\_time`: Last validated activity timestamp.
* `logout\_time`: Logout or invalidation timestamp, where applicable.
* `created\_by` and `created\_date`, if required by existing audit
conventions.
* `updated\_by` and `updated\_date`, if required by existing audit
conventions.

Use database-appropriate data types, timestamp conventions, primary
keys, indexes, and constraints.

Enforce the one-active-session invariant at the database level where
supported. For example, if the database engine supports filtered or
partial unique indexes, consider a unique index on `user\_id` for rows
whose status is `ACTIVE`. Otherwise, use an equivalent concurrency-safe
constraint or locking strategy.

Do not rely solely on an application-level check followed by an insert.
Concurrent login requests could otherwise create multiple active
records.

Do not store passwords, reusable credentials, or unnecessary sensitive
information in this table. Avoid logging session IDs or tokens.

## 4\. Login Flow

### Scenario A: No Existing Active Session

1. Authenticate the submitted credentials using the existing
authentication mechanism.
2. Verify that the user is authorized to access the application.
3. Regenerate the HTTP session ID after successful authentication to
prevent session fixation.
4. Atomically create the user's active session record in
`tccs\_session`.
5. Associate the database record with the newly authenticated HTTP
session.
6. Allow access to protected application functions.

### Scenario B: An Existing Active Session Is Detected

1. Authenticate the submitted credentials before disclosing whether an
existing session exists.
2. Look up the active session for the authenticated user.
3. If a valid active session belongs to a different login session, do
not replace it immediately.
4. Display a confirmation page or modal using the existing JSP and UI
conventions.

Suggested message:

> An existing login session was detected for your account. Continuing
> will log out the existing session. Do you want to proceed?

Provide two actions:

* **Continue:** Confirm replacement of the existing session.
* **Cancel:** Cancel the new login attempt without affecting the
existing session.

Do not disclose the existing session ID, token, or unnecessary device,
browser, or IP details.

A request from another tab or window sharing the same valid HTTP session
must not be treated as a new independent login. The same authenticated
session must remain usable in all its tabs and windows.

### Scenario C: User Confirms the New Login

When the user selects **Continue**:

1. Revalidate the authentication state and pending login request.
2. Verify that the confirmation belongs to the same authenticated user
and pending login attempt.
3. Use a concurrency-safe transaction or locking mechanism to replace
the old active session.
4. Mark the old session as `REPLACED` and record the invalidation time.
5. Invalidate the old HTTP session through the application's
session-management mechanism where feasible.
6. Create and register the new active session atomically.
7. Ensure that only the new session can access protected application
functions.
8. Redirect the new session to the appropriate landing page.

Use a secure, short-lived server-side pending-login record or an
equivalent mechanism bound to the authenticated user and login attempt.
Do not trust a browser-supplied user ID, session ID, or replacement
flag.

Do not hold database locks while waiting for the user to confirm. If the
database operation fails, roll back the operation and show a generic
error. Never permit two active sessions as a fallback.

### Scenario D: User Cancels the New Login

When the user selects **Cancel**:

1. Cancel the pending login.
2. Leave the existing active session unchanged.
3. Do not create a new active session.
4. Clear pending authentication state and temporary credentials.
5. Return the user to the login page with a suitable message.

## 5\. Notify and Disable the Old Session

After a new login replaces an existing session, the old session must no
longer access protected application functionality.

Suggested message for the old session:

> A new login session was detected for your account. Your current
> session has been disabled. Please log in again.

Requirements:

1. Validate the current authenticated session against `tccs\_session` on
every protected request, or use an equivalent mechanism that
guarantees enforcement before protected business logic runs.
2. If the session record is absent, is not `ACTIVE`, or does not match
the current authenticated user and session identity, reject the
request.
3. Invalidate the old HTTP session and clear its security context.
4. Prevent access to controllers, services, APIs, and protected
resources.
5. Redirect normal browser requests to an appropriate session-disabled
or session-expired page.
6. Return an appropriate HTTP status, such as `401 Unauthorized`, for
APIs or asynchronous requests where a redirect is inappropriate.
7. Display the notification without allowing the disabled session to
regain authenticated access.

Do not rely only on calling `HttpSession.invalidate()` from the new
login request. That may not immediately invalidate an old session on
another application instance or device. The database-backed
authorization check must remain authoritative.

## 6\. Enforce Single-Session Authorization

Integrate validation into the application's existing authentication
filter, Spring MVC interceptor, or equivalent common security component.

For each protected request:

* Obtain the authenticated user identity from the trusted server-side
security context.
* Obtain the current HTTP session identity.
* Verify that the matching database record exists and is `ACTIVE`.
* Verify that the record belongs to the authenticated user.
* Reject access if the session has been replaced, logged out, expired,
or revoked.
* Update `last\_access\_time` using a suitable activity-tracking or
throttling strategy.
* Exclude only the minimum necessary public endpoints, such as login,
logout, required static resources, and the session-disabled
notification page.

Public endpoints must not become a route to bypass authentication or
authorization.

If the application runs on multiple instances, all instances must use
the same authoritative session state. Do not rely solely on local JVM
memory.

Fail closed: if the session state cannot be verified because the
database is unavailable, do not authorize protected requests based on
stale or unverified session state.

## 7\. Multitab and Multilogin Behaviour

The implementation must follow this behaviour:

\---

Action                              Expected behaviour

\---

Open another tab in the same        Allowed
authenticated browser session

Open another window using the same  Allowed
browser session cookie

Refresh a page in the same          Allowed
authenticated browser session

Navigate between pages in multiple  Allowed
tabs sharing the same session

Submit forms or make AJAX requests  Allowed, subject to existing
from tabs sharing the same session  security controls

Log in from another browser with an Confirmation required if an active
independent session                 session exists

Log in from another device with an  Confirmation required if an active
independent session                 session exists

Confirm the new independent login   Old session is replaced; new
session becomes active

Cancel the new login                Existing session remains active

Old session sends a request after   Request rejected; show
replacement                         session-disabled notification where
appropriate

User logs out normally              Session is invalidated and database
record is marked `LOGGED\_OUT`

Session expires                     Session is marked `EXPIRED` or
otherwise made inactive

Two independent login attempts are  Database concurrency controls
confirmed concurrently              ensure no more than one active
session remains
---

Important implementation rules:

* Do not implement single-tab or single-window restrictions.
* Do not generate or validate unique browser-tab identifiers for
authorization.
* Do not block requests based on the number of open tabs or windows.
* Do not add tab registration, tab ownership, or tab heartbeat
endpoints.
* Tabs and windows sharing the same valid HTTP session cookie must
remain functional.
* Once that session is replaced or logged out, all tabs and windows
using it must lose authenticated access.

## 8\. Security Requirements

* Preserve existing password verification and authentication logic.
* Regenerate the HTTP session ID after authentication.
* Protect confirmation and logout actions against CSRF using the
existing CSRF mechanism.
* Use POST for confirmation and other state-changing actions.
* Bind confirmation to the authenticated user, the pending login
attempt, and a short expiration time.
* Never accept a client-supplied session ID as proof of authorization.
* Never store passwords or reusable authentication credentials in
`tccs\_session`.
* Use parameterized SQL or the existing ORM/data-access framework.
* Do not expose session identifiers, tokens, credentials, SQL errors,
or stack traces in browser responses or logs.
* Fail closed when session status cannot be verified.
* Apply appropriate session cookie attributes, including `HttpOnly`,
`Secure` in HTTPS deployments, and an appropriate `SameSite` policy.
* Preserve role-based and resource-level authorization.
* Ensure that replacement enforcement cannot be bypassed through
direct URLs, alternate HTTP methods, or AJAX requests.
* Preserve existing CSRF controls and do not disable them to make
login or logout easier.

## 9\. Transactions and Concurrency

The session replacement operation must be atomic and safe under
concurrent login attempts.

Use the database engine's supported transaction isolation, row locking,
unique constraints, or equivalent mechanisms to ensure that two
concurrent requests cannot both establish independent active sessions
for the same user.

Requirements:

1. Keep the critical database updates in a transaction.
2. Do not hold database locks while waiting for user confirmation.
3. Define what happens if two login attempts for the same account are
confirmed nearly simultaneously.
4. Ensure the final database state has no more than one `ACTIVE`
session for that user.
5. Ensure a session that loses a replacement race cannot access
protected resources.
6. Do not invalidate the old session before the replacement operation
can be committed safely, unless the implementation has a reliable
recovery strategy.
7. Handle database exceptions and transaction rollback without granting
unauthorized access.

If an active-session uniqueness constraint prevents a replacement,
handle the conflict explicitly and safely rather than bypassing the
constraint.

## 10\. Logout, Expiration, and Cleanup

Integrate with the existing logout and session-expiration lifecycle.

* On normal logout, invalidate the HTTP session and mark its database
record `LOGGED\_OUT`.
* On session expiry, mark the record `EXPIRED` or otherwise ensure it
is no longer considered active.
* Ensure an old session cannot become valid again after replacement or
logout.
* Provide a cleanup strategy for stale records, subject to audit and
retention requirements.
* Do not treat a stale database row as an active session indefinitely.
* Define how abandoned sessions are reconciled without allowing a
second login to bypass the confirmation requirement when the old
session is still valid.
* Keep database state consistent if application shutdown, network
failure, or session invalidation fails.

## 11\. Suggested Implementation Components

Adapt these to the actual codebase rather than duplicating existing
functionality:

* Database DDL script for `tccs\_session`.
* Session entity/model, if appropriate.
* Session repository or DAO.
* Session management service.
* Login controller changes.
* Existing authentication filter or Spring MVC interceptor changes.
* JSP for existing-session confirmation.
* JSP or view for session-disabled notification.
* Logout integration.
* Session expiration and stale-record cleanup.
* Unit and integration tests.

Keep database access, business logic, and controller responsibilities
separate. Follow the existing project package structure, error-handling
conventions, and coding standards.

## 12\. Testing Requirements

Provide automated tests or documented reproducible tests for:

1. First login creates one active session record.
2. Multiple tabs sharing the same authenticated session remain
functional.
3. Multiple windows sharing the same browser session cookie remain
functional.
4. A second independent login displays the confirmation.
5. Canceling confirmation preserves the old session.
6. Confirming replacement disables the old session.
7. All tabs sharing the old session lose access after replacement.
8. The new session can access authorized resources.
9. Invalid or expired confirmation requests are rejected.
10. Forged user IDs or session IDs cannot replace another user's
session.
11. CSRF protection remains effective.
12. Logout updates the database and blocks subsequent protected access.
13. Session expiry and stale-session cleanup behave correctly.
14. Concurrent login attempts never leave more than one active session.
15. Multiple application instances enforce the same session state.
16. Database failure does not permit unauthorized access.
17. Existing role-based authorization and login functionality remain
intact.
18. AJAX requests and form submissions from a replaced session are
rejected before protected business logic executes.

## 13\. Deliverables

Provide:

1. Database DDL for creating `tccs\_session`.
2. Required indexes and constraints.
3. Java implementation with complete class names and package locations.
4. Spring MVC configuration changes.
5. JSP changes for existing-session confirmation and session-disabled
notification.
6. Transaction and concurrency handling.
7. Logout and expiry integration.
8. Unit and integration tests.
9. Deployment and rollback instructions.
10. A concise explanation of how the implementation prevents multiple
active login sessions.

Before implementation, inspect the actual database engine and existing
authentication architecture. Do not assume dependencies or frameworks
that are not present. Avoid unnecessary architectural changes and
preserve backward compatibility.

## 14\. Acceptance Criteria

The implementation is complete only when all of the following are true:

* At every point in time, each user account has no more than one
session authorized to access protected application resources.
* A new independent login requires explicit confirmation when a valid
existing session is detected.
* Confirming replacement disables the old session and activates the
new session safely.
* Canceling the replacement leaves the existing session unchanged.
* Multiple tabs and windows sharing the same valid authenticated HTTP
session remain allowed.
* Every tab and window using a replaced or logged-out session loses
access to protected resources.
* Concurrent login attempts cannot bypass the single-active-session
policy.
* Database failure does not cause protected requests to be authorized
without verification.
* Existing authentication, authorization, CSRF protection, and
application behaviour remain intact.

**Critical distinction:** `tccs\_session` enforces one active
authenticated login per user. It must not enforce one browser tab per
user. Tabs sharing the same valid HTTP session are allowed; independent
authenticated sessions are subject to the replacement-confirmation
workflow.

