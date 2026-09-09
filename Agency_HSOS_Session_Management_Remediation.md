# Penetration Test Remediation – Session Management

## 1. Scope

This remediation covers the session management vulnerabilities identified for the **Agency/HSOS application**, specifically the:

```text
/login.do
```

login flow.

The application architecture involved in the authentication and session flow is:

- **ForgeRock** – authentication / identity management
- **IBM Liberty** – application server and HTTP session management
- **Redis** – centralized HTTP session storage
- **Agency/HSOS application** – application protected by the authenticated session

The application project consists of multiple applications. However, this remediation is limited to the **Agency/HSOS `/login.do` authentication and session-management flow** and does not cover other applications unless explicitly stated.

### Current Session Architecture

The application uses the Liberty-managed HTTP session.

Liberty is configured to persist HTTP session information in Redis. Therefore, HTTP session state is centrally maintained in Redis and can be shared across multiple application instances.

```text
User
  |
  | HTTPS
  v
/login.do
  |
  v
ForgeRock
  |
  | Successful Authentication
  v
Agency/HSOS
  |
  | HTTP Session
  v
Liberty
  |
  | Session Persistence
  v
Redis
```

---

# 2. Penetration Test Findings

The penetration test identified the following session-management issues.

## Finding 1 – Concurrent Login Allowed

The application does not currently restrict the number of active login sessions associated with a single user account.

This allows the same account to be authenticated from multiple browsers or devices concurrently.

## Finding 2 – Improper Session Termination

After the user logs out from the application, the previous authenticated session remains usable or the user can be automatically authenticated again when accessing the login flow.

Specifically, the penetration test observed that after logout, accessing the login flow could result in the user being logged in automatically without entering a password.

This behaviour was not consistently reproducible during testing.

## Finding 3 – Session ID Not Regenerated After Authentication

The application should ensure that a new session identifier is issued after successful authentication.

The session identifier established before authentication must not continue to be used as the authenticated session identifier.

This is required to mitigate session fixation risks.

---

# 3. Remediation Requirements

## 3.1 Disable Concurrent Login

### Objective

Ensure that a user account can have only **one active authenticated Agency/HSOS application session** at a time.

If the same user successfully authenticates from another browser or device, the existing authenticated session must be invalidated.

### Expected Behaviour

Example:

```text
Browser A
    |
    | Login as USER001
    v
Session A - ACTIVE


Browser B
    |
    | Login as USER001
    v
Session B - ACTIVE
```

After the second successful login:

```text
Session A - INVALIDATED
Session B - ACTIVE
```

The user must no longer be able to access authenticated Agency/HSOS functions using Session A.

### Implementation

A unique active-session record should be maintained for each authenticated user.

For example:

```text
Redis

USER_SESSION:USER001
        |
        +-- SESSION_ID = abc123
```

When USER001 successfully authenticates:

1. Retrieve the existing active session for the user.
2. If an existing active session is found, invalidate the existing session.
3. Complete creation/establishment of the new authenticated session.
4. Store the new session identifier as the user's active session.
5. Allow the user to access the application using the new session.

Example:

```text
Existing:

USER_SESSION:USER001
    SESSION_ID = abc123


New login:

USER001 authenticates successfully
        |
        v
Invalidate abc123
        |
        v
Create new authenticated session
        |
        v
USER_SESSION:USER001
    SESSION_ID = xyz789
```

### Important Consideration

The concurrent-login check must be performed **after successful authentication**.

An unauthenticated request must not overwrite or invalidate an existing authenticated session.

The implementation should also account for simultaneous login requests. The active-session record should be updated in a way that prevents race conditions where two concurrent authentication requests could both become active sessions.

### Acceptance Criteria

- User can authenticate successfully from Browser A.
- User authenticates using the same account from Browser B.
- Browser B becomes the active session.
- Browser A can no longer use the previous authenticated session.
- Browser A is redirected to the login/authentication flow.
- The behaviour remains consistent when requests are distributed across multiple Liberty instances.
- The same user cannot maintain two active Agency/HSOS authenticated sessions.

---

# 3.2 Proper Session Invalidation on Logout

## Objective

Ensure that logout completely terminates the authenticated Agency/HSOS application session.

After logout, the previous authenticated session must no longer be usable.

### Current Problem

The penetration test observed the following behaviour:

```text
User
  |
  | Login
  v
Authenticated Session
  |
  | Logout
  v
Login Page
  |
  | Access /login.do again
  v
User may be automatically authenticated
```

This indicates that terminating the application HTTP session alone may not be sufficient if the authentication state maintained by ForgeRock remains active.

### Required Logout Flow

Logout should invalidate the relevant application session and terminate the relevant authentication state maintained by ForgeRock.

Expected flow:

```text
User
  |
  | Logout
  v
Agency/HSOS
  |
  +----> Invalidate HTTP Session
  |             |
  |             v
  |          Liberty
  |             |
  |             v
  |           Redis
  |        Session invalidated
  |
  +----> Terminate ForgeRock authentication/session state
                |
                v
           ForgeRock
         Session terminated
```

### Application HTTP Session

The application must explicitly invalidate the current HTTP session during logout.

Conceptually:

```java
HttpSession session = request.getSession(false);

if (session != null) {
    session.invalidate();
}
```

The application must not retain authenticated user information in another application-managed session after logout.

Because Liberty is responsible for HTTP session management and Redis is used as the session store, invalidating the Liberty HTTP session must result in the corresponding session state no longer being usable.

### ForgeRock Authentication Session

The application must also ensure that the relevant ForgeRock authentication session/state is terminated according to the configured ForgeRock logout mechanism.

This is important because:

```text
Application HTTP Session
        !=
ForgeRock Authentication Session
```

Invalidating only the application session may result in:

```text
Application Session
        |
        X  Invalidated

ForgeRock Session
        |
        ✓  Still Active
```

A subsequent request to the authentication flow may therefore be silently authenticated by ForgeRock.

The final implementation must ensure that logout terminates the authentication state that allows the user to be automatically authenticated.

### Logout Sequence

The recommended logical sequence is:

```text
1. Receive logout request
2. Identify the current authenticated user/session
3. Terminate the relevant ForgeRock authentication state
4. Invalidate the Agency/HSOS HTTP session
5. Remove/clear the active-session association for the user
6. Clear the application session cookie where applicable
7. Redirect the user to the unauthenticated login page
```

The exact ordering may be adjusted according to the existing ForgeRock integration, but the final state must ensure that neither the application session nor the authentication state can be reused to silently authenticate the user.

### Browser Back Button

After logout, using the browser Back button must not restore access to authenticated pages.

Where appropriate, authenticated responses should also use suitable cache-control headers to prevent sensitive authenticated pages from being served from the browser cache.

For example:

```text
Cache-Control: no-store
Pragma: no-cache
```

The application should ensure that these headers are applied according to the existing security and application requirements.

### Acceptance Criteria

After logout:

1. The Agency/HSOS HTTP session is invalidated.
2. The corresponding Redis-backed session is no longer usable.
3. The relevant ForgeRock authentication/session state is terminated.
4. The active-session association for the user is removed or updated appropriately.
5. Accessing an authenticated page redirects the user to authentication.
6. Accessing `/login.do` does **not** automatically authenticate the user.
7. The user must provide valid authentication credentials again.
8. The browser Back button does not restore access to authenticated pages.
9. A previously captured session cookie cannot be reused to access authenticated resources.

---

# 3.3 Session ID Regeneration After Successful Authentication

## Objective

Prevent session fixation by ensuring that the session identifier used before authentication is not reused as the authenticated session identifier.

### Required Behaviour

Before authentication:

```text
Session ID
    |
    v
ABC123
```

After successful authentication:

```text
Session ID
    |
    v
XYZ789
```

Therefore:

```text
Pre-authentication Session ID
        !=
Post-authentication Session ID
```

### Required Flow

```text
Unauthenticated Request
        |
        v
Session A
        |
        | ForgeRock Authentication
        v
Authentication Successful
        |
        v
Change / Regenerate Session ID
        |
        v
Session B
        |
        v
Authenticated Agency/HSOS Session
```

The old unauthenticated session identifier must no longer be usable as the authenticated session identifier.

### Liberty / Servlet Implementation

The implementation should use the Liberty/Servlet container's supported session-ID regeneration mechanism rather than manually generating a session cookie.

Where supported by the application's Servlet API/runtime, the application should use:

```java
request.changeSessionId();
```

after successful authentication and before establishing the authenticated application state.

If `changeSessionId()` is not available in the application's current Servlet API/runtime, the implementation should use the Liberty-supported mechanism for session ID regeneration.

### Important Consideration

The session ID must be changed **after successful authentication**.

The logical sequence should be:

```text
1. User accesses /login.do
2. Authentication is performed by ForgeRock
3. Authentication succeeds
4. Session ID is regenerated/changed
5. Authenticated user information is established
6. User accesses protected Agency/HSOS resources
```

The application must not simply copy the old session into a newly created session without ensuring that the old session identifier is no longer usable.

### Session Cookie

The authenticated session must be associated with the newly generated session identifier.

The application should rely on the Liberty/Servlet container to issue/manage the session cookie rather than manually constructing the session cookie.

The session cookie should retain the existing required security attributes, including as applicable:

- `Secure`
- `HttpOnly`
- appropriate `SameSite` configuration

The exact values should follow the application's deployment and authentication requirements.

### Acceptance Criteria

- Session ID before authentication is recorded.
- User successfully authenticates.
- Session ID after authentication is different from the pre-authentication session ID.
- The old session ID cannot be used to access authenticated resources.
- The new session ID is managed by Liberty.
- The authenticated session remains available when requests are routed to another Liberty instance through the shared Redis session store.

---

# 4. Redis Session Considerations

Redis is used as the centralized session store and Liberty manages the HTTP session lifecycle.

Therefore, application code should **not directly manipulate Redis session keys** unless required by the existing architecture and explicitly approved.

The preferred model is:

```text
Application
    |
    | HTTP Session API
    v
Liberty
    |
    | Session Management
    v
Redis
```

Rather than:

```text
Application
    |
    | Direct Redis manipulation
    v
Redis
```

Session creation, invalidation and session-ID changes should be handled through the Liberty/Servlet session-management mechanism wherever possible.

This ensures that the application remains compatible with:

- Multiple Liberty instances
- Redis-backed session persistence
- Session expiration
- Container-managed session cookies
- Container-managed session invalidation

## Active Session Tracking

For the concurrent-login requirement, a separate logical mapping may be maintained to determine the active session for each authenticated user.

Conceptually:

```text
Redis
------------------------------------------------
USER_SESSION:<USER_ID>
    ACTIVE_SESSION_ID = <SESSION_ID>
------------------------------------------------
```

The actual key format and implementation should follow the application's existing Redis/session conventions.

The application must ensure that this mapping does not become a second independent source of truth that can diverge from the Liberty-managed session.

If the application maintains an active-session mapping, the mapping must be cleaned up when:

- The user logs out.
- The session expires.
- The existing session is invalidated by another login.
- The application detects that the session is no longer valid.

A TTL should be considered for any separate active-session mapping so that stale records do not remain indefinitely.

---

# 5. End-to-End Expected Login Flow

The expected login flow after remediation is:

```text
                         +----------------+
                         |    Browser     |
                         +-------+--------+
                                 |
                                 | /login.do
                                 v
                         +-------+--------+
                         | Agency / HSOS  |
                         +-------+--------+
                                 |
                                 v
                         +-------+--------+
                         |   ForgeRock    |
                         | Authentication |
                         +-------+--------+
                                 |
                         Authentication
                            Successful
                                 |
                                 v
                    +------------+-------------+
                    | Regenerate Session ID    |
                    +------------+-------------+
                                 |
                                 v
                         +-------+--------+
                         |    Liberty    |
                         | HTTP Session  |
                         +-------+--------+
                                 |
                                 v
                              Redis
                                 |
                                 v
                     Authenticated Session
```

The important security property is:

```text
Pre-auth Session ID
        |
        X
        |
Successful Authentication
        |
        v
New Authenticated Session ID
```

---

# 6. Expected Logout Flow

```text
Authenticated User
        |
        | Logout
        v
+-------+--------+
| Agency / HSOS |
+-------+--------+
        |
        +-------------------------+
        |                         |
        v                         v
Invalidate HTTP            Terminate ForgeRock
Session                    Authentication State
        |                         |
        v                         v
     Liberty                  ForgeRock
        |                    Session terminated
        v
      Redis
 Session invalidated
        |
        +------------+------------+
                     |
                     v
          User is unauthenticated
```

After logout:

```text
/login.do
     |
     v
Authentication required
     |
     v
Username + Password
     |
     v
Successful authentication
     |
     v
New session ID
     |
     v
Authenticated Agency/HSOS session
```

The user must not be silently authenticated using the previous ForgeRock authentication state.

---

# 7. Test Scenarios

## Test Case 1 – Concurrent Login

### Objective

Verify that only one active authenticated session is allowed for a user.

### Steps

1. Open Browser A.
2. Login using User A.
3. Confirm access to an authenticated Agency/HSOS page.
4. Open Browser B.
5. Login using the same User A account.
6. Confirm that Browser B can access authenticated Agency/HSOS pages.
7. Return to Browser A.
8. Attempt to access the previously authenticated page.
9. Attempt to access another authenticated Agency/HSOS function.

### Expected Result

Browser B remains authenticated.

Browser A must no longer be able to use the previous authenticated session and must be redirected to authentication.

```text
Browser A
    |
    X Session invalidated

Browser B
    |
    ✓ Session active
```

---

## Test Case 2 – Logout

### Objective

Verify that logout completely terminates the application and relevant authentication session.

### Steps

1. Login successfully.
2. Access an authenticated Agency/HSOS page.
3. Logout.
4. Click the browser Back button.
5. Attempt to access the previously authenticated page.
6. Access `/login.do`.
7. Attempt to continue without entering credentials.
8. Verify whether the user is automatically authenticated.
9. Attempt to access an authenticated resource using the previously captured session cookie, if available.

### Expected Result

- The previous authenticated session is invalidated.
- Previously authenticated pages are not accessible.
- Browser Back does not restore authenticated access.
- `/login.do` does not automatically authenticate the user.
- Authentication credentials are required again.
- The previous session cookie cannot be reused to access authenticated resources.

---

## Test Case 3 – Session ID Regeneration

### Objective

Verify that the authenticated session does not reuse the pre-authentication session identifier.

### Steps

1. Access `/login.do`.
2. Record the session cookie/session ID before authentication.
3. Complete successful authentication.
4. Record the session cookie/session ID after authentication.
5. Compare the two session IDs.
6. Attempt to reuse the pre-authentication session ID, where technically possible.

### Expected Result

```text
Pre-authentication Session ID
        !=
Post-authentication Session ID
```

The pre-authentication session ID must not provide access to authenticated resources.

---

## Test Case 4 – Multi-Instance Session

### Objective

Verify that the session security controls continue to work when the application is deployed across multiple Liberty instances.

### Steps

1. Login to Agency/HSOS.
2. Send authenticated requests through the normal load-balanced environment.
3. Ensure requests can be processed by different Liberty instances where applicable.
4. Perform logout.
5. Attempt to reuse the previous session.
6. Login again from another browser or instance.
7. Verify the previous session is invalidated.

### Expected Result

The session state is consistently maintained through Redis.

Logout and concurrent-login invalidation must work regardless of which Liberty instance processes the request.

---

## Test Case 5 – Concurrent Login Race Condition

### Objective

Verify that simultaneous login requests do not result in two active sessions.

### Steps

1. Open two browsers or clients.
2. Submit authentication for the same user at approximately the same time.
3. Complete both authentication flows.
4. Attempt to access authenticated resources from both clients.

### Expected Result

Only one session is active.

One of the sessions must be invalidated according to the defined concurrent-login behaviour.

---

# 8. Configuration / Code Changes

The implementation should include the following changes:

| Requirement | Remediation |
|---|---|
| Concurrent login | Maintain one active authenticated session per user |
| Concurrent login | Invalidate the user's previous session when a new authentication succeeds |
| Concurrent login | Ensure the active-session update handles concurrent login requests safely |
| Logout | Invalidate the Liberty HTTP session |
| Logout | Terminate the relevant ForgeRock authentication/session state |
| Logout | Remove or invalidate the active-session association |
| Logout | Ensure Redis no longer provides a usable authenticated session |
| Logout | Clear the relevant session cookie where applicable |
| Session fixation | Regenerate/change the session ID after successful authentication |
| Session cookie | Ensure the authenticated session uses the newly generated session ID |
| Session cookie | Ensure required cookie security attributes remain enabled |
| Multi-instance | Continue using Liberty-managed Redis session storage |
| Browser Back | Prevent cached authenticated pages from restoring apparent access |
| Session expiry | Ensure stale active-session mappings are removed/expire appropriately |

---

# 9. Implementation Notes

## 9.1 Do Not Rely on Client-Side Logout Alone

Logout must not simply redirect the browser to `/login.do`.

The server-side session must be invalidated.

Incorrect:

```text
Logout
  |
  v
Redirect to /login.do
```

Required:

```text
Logout
  |
  +--> Invalidate server-side HTTP session
  |
  +--> Terminate relevant ForgeRock authentication state
  |
  +--> Clear active-session association
  |
  v
Redirect to /login.do
```

## 9.2 Do Not Store Authentication State Only in the Browser

The browser session cookie should only identify the server-managed session.

The application must not rely solely on a client-side value to determine whether the user remains authenticated.

## 9.3 Do Not Directly Delete Redis Keys Unless Required

Since Liberty manages the HTTP session and Redis is the session store, the application should preferably invalidate the session through the Servlet/Liberty API.

Direct deletion of Redis session keys can cause inconsistencies with the Liberty session-management lifecycle.

## 9.4 Session ID Must Not Be Manually Constructed

The application should allow Liberty/the Servlet container to generate and manage the session identifier.

The application should use the supported session-ID change mechanism after successful authentication.

---

# 10. Definition of Done

The penetration-test findings will be considered remediated when all of the following are demonstrated:

- [ ] Only one active authenticated Agency/HSOS session is allowed per user.
- [ ] A new successful login invalidates the user's previous authenticated session.
- [ ] Concurrent login requests cannot result in two active sessions.
- [ ] Logout invalidates the Agency/HSOS HTTP session.
- [ ] Logout terminates the relevant ForgeRock authentication state.
- [ ] Logout removes or invalidates the user's active-session association.
- [ ] The user cannot automatically authenticate again through `/login.do` after logout.
- [ ] The browser Back button cannot restore access to authenticated pages.
- [ ] A previously captured session cookie cannot be reused to access authenticated resources.
- [ ] A new session ID is issued/established after successful authentication.
- [ ] The pre-authentication session ID is different from the post-authentication session ID.
- [ ] The pre-authentication session ID cannot be used to access authenticated resources.
- [ ] Session invalidation works correctly with Liberty and Redis.
- [ ] The behaviour is consistent across multiple Liberty instances.
- [ ] All identified penetration-test scenarios have been successfully retested.

---

# 11. Security Validation Summary

The remediation should establish the following security properties:

```text
                    AUTHENTICATION
                         |
                         v
              +---------------------+
              | Successful Login    |
              +----------+----------+
                         |
                         v
              +---------------------+
              | Change Session ID   |
              +----------+----------+
                         |
                         v
              +---------------------+
              | Authenticated       |
              | Liberty Session     |
              +----------+----------+
                         |
                         v
                       Redis


                    SECOND LOGIN
                         |
                         v
              +---------------------+
              | Same User Login     |
              +----------+----------+
                         |
                         v
              +---------------------+
              | Invalidate Previous |
              | Session             |
              +----------+----------+
                         |
                         v
              +---------------------+
              | New Active Session  |
              +---------------------+


                       LOGOUT
                         |
                         v
              +---------------------+
              | Terminate ForgeRock |
              | Authentication      |
              +----------+----------+
                         |
                         v
              +---------------------+
              | Invalidate Liberty  |
              | HTTP Session        |
              +----------+----------+
                         |
                         v
              +---------------------+
              | Redis Session       |
              | No Longer Usable    |
              +---------------------+
                         |
                         v
                 Unauthenticated
```

The final implementation should ensure that authentication, session creation, session ID regeneration, concurrent-login control, and logout are treated as a single end-to-end session-management lifecycle rather than as independent controls.
