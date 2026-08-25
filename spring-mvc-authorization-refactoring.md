# Spring MVC Authorization Refactoring — Full Implementation Specification

## 1. Objective

Refactor the existing legacy Spring MVC application to centralize duplicated authentication and authorization logic using a common annotation-based mechanism.

The application currently contains many controllers with repeated logic for:

- Resolving the current `userId`
- Checking whether the user is logged in
- Redirecting unauthenticated users to the login page
- Checking whether an agent code exists
- Checking whether the user has permission to access a function
- Retrieving the user's authorization level
- Setting `COMMON_AUTHORIZED_LEVEL`
- Displaying permission error messages
- Returning the existing controller view when permission is denied

The objective is to remove this duplicated infrastructure code while **preserving all existing business behavior**.

This is a **refactoring**, not a functional redesign.

---

# 2. Non-Negotiable Requirement

## Do not change business logic

The implementation MUST NOT change:

- Business calculations
- DAO business operations
- Database queries
- DAO parameters
- Transaction behavior
- Return-code interpretation
- Form processing
- Request parameter handling
- Session attribute names
- Session attribute values
- JSPs
- View names
- Redirect destinations
- Existing success messages
- Existing error messages
- Existing exception handling
- Existing `try/catch` behavior
- `@SecurityAudit`
- Controller-specific business rules
- Existing agent-related processing

Only duplicated **authentication/authorization infrastructure** should be moved.

If it is unclear whether a piece of code is authentication/authorization logic or business logic, **leave it in the controller**.

Behavior preservation takes priority over code reduction.

---

# 3. Current Application Pattern

The current controllers commonly contain code such as:

```java
String userId = resolveUserId(session);

if (userId.isEmpty()) {
    return PageRedirect.REDIRECT.getPath()
            + PageRedirect.LOGIN.getPath();
}
```

Then:

```java
String agtCode = asString(
        session.getAttribute(
                SessionAttributeKey.COMMON_AGENT_CODE.getKey()
        )
);

if (agtCode.isEmpty()) {
    return PageRedirect.REDIRECT.getPath()
            + PageRedirect.AGENT_SEARCH.getPath();
}
```

Then authorization:

```java
session.setAttribute(
        SessionAttributeKey.COMMON_AUTHORIZED_LEVEL.getKey(),
        "00"
);

if (!NumericStringConstants.ZERO.equalsIgnoreCase(
        authDao.isAuthorized(
                userId,
                PermissionName.AGENT_REPAYMENT.getKey()
        )
)) {

    model.addAttribute(
            ModelAttributeKey.ERRORMESSAGE.getKey(),
            "No permission to access Agent Repayment."
    );

    return VIEW;
}
```

Then:

```java
session.setAttribute(
        SessionAttributeKey.COMMON_AUTHORIZED_LEVEL.getKey(),
        authDao.authorizedLevel(
                userId,
                PermissionName.AGENT_REPAYMENT.getKey()
        )
);
```

This pattern is repeated across controllers.

---

# 4. Different Pages Have Different Requirements

Not every page requires permission.

The implementation MUST support three scenarios.

## Scenario A — Existing behavior / no centralized authorization

A controller without the new annotation must continue behaving exactly as it does today.

Example:

```java
@GetMapping
public String show(...) {
    ...
}
```

No new authentication or authorization behavior should automatically be applied.

---

## Scenario B — Login required, but no permission

Example:

```java
@RequiresAuthorization
@GetMapping
public String show(...) {
    ...
}
```

This means:

```text
Resolve user
    ↓
User exists?
    ├── No  → existing login redirect
    └── Yes → execute controller
```

It MUST NOT call:

```java
authDao.isAuthorized(...)
```

or:

```java
authDao.authorizedLevel(...)
```

---

## Scenario C — Login + permission required

Example:

```java
@RequiresAuthorization(
        permissionName = PermissionName.AGENT_REPAYMENT
)
@GetMapping
public String show(...) {
    ...
}
```

This means:

```text
Resolve user
    ↓
Login check
    ↓
Permission check
    ↓
Authorized?
    ├── No  → existing permission failure behavior
    └── Yes → execute controller
```

---

# 5. Recommended Package Structure

The common infrastructure belongs in the shared `core` package because both applications/modules need to use it.

Recommended structure:

```text
src
└── com
    └── aiab
        ├── core
        │   ├── annotation
        │   │   └── RequiresAuthorization.java
        │   │
        │   ├── security
        │   │   ├── AuthorizationService.java
        │   │   ├── UserContextResolver.java
        │   │   └── AuthorizationInterceptor.java
        │   │
        │   ├── exception
        │   │   └── ...
        │   │
        │   ├── framework
        │   │   └── web
        │   │       └── ...
        │   │
        │   └── ...
        │
        ├── commission
        │   └── ...
        │
        └── hccss
            ├── controller
            ├── dao
            ├── dto
            ├── enums
            ├── exception
            └── ...
```

Do NOT put the shared authorization implementation under:

```text
hccss
```

or:

```text
commission
```

because it is common infrastructure.

---

# 6. Annotation

Create:

```java
package com.aiab.core.annotation;

@Target({
        ElementType.TYPE,
        ElementType.METHOD
})
@Retention(RetentionPolicy.RUNTIME)
public @interface RequiresAuthorization {

    boolean loginRequired() default true;

    PermissionName permissionName() default PermissionName.NONE;

    PermissionLevel[] permissionLevels() default {};
}
```

Use the project's existing enum/value for "no permission" if one already exists.

Do not create `PermissionName.NONE` if the project already has an appropriate existing value.

---

# 7. Meaning of the Annotation

## No annotation

```java
public String show(...) {
```

Means:

> Do not introduce any new centralized authentication/authorization behavior.

---

## Login only

```java
@RequiresAuthorization
```

Means:

> The user must be authenticated.

No permission DAO call should be performed.

---

## Login + permission

```java
@RequiresAuthorization(
        permissionName = PermissionName.AGENT_REPAYMENT
)
```

Means:

> The user must be authenticated and authorized for this permission.

---

## `loginRequired = false`

Support:

```java
@RequiresAuthorization(
        loginRequired = false
)
```

This explicitly indicates that login is not required.

However, this should only be used when there is an actual use case.

For a completely public page, **no annotation is preferred**.

---

# 8. Annotation Precedence

Support annotations at both class and method level.

Example:

```java
@RequiresAuthorization(
        permissionName = PermissionName.AGENT_REPAYMENT
)
public class AgentRepaymentController {
```

The annotation applies to controller methods unless overridden.

Method-level configuration takes precedence over class-level configuration.

Resolution order:

```text
Method annotation
        ↓
Class annotation
        ↓
No annotation
```

If a method has its own annotation, do not also execute the class-level authorization configuration.

---

# 9. UserContextResolver

Create a shared component:

```text
com.aiab.core.security.UserContextResolver
```

Example:

```java
public class UserContextResolver {

    public String resolveUserId(HttpSession session) {
        // Existing resolveUserId logic
    }
}
```

Move the existing `resolveUserId()` logic into this class.

Do not redesign the logic.

---

# 10. Preserve Existing User Resolution

The current implementation checks multiple locations.

It should continue to check:

1. `COMMON_USER_ID`
2. `SecurityContextHolder`
3. Spring Security authentication
4. Session `SPRING_SECURITY_CONTEXT`
5. Authentication inside the session security context

For example, the existing logic:

```java
String userId = asString(
        session.getAttribute(
                SessionAttributeKey.COMMON_USER_ID.getKey()
        )
);
```

must continue to work.

Then:

```java
Authentication authentication =
        SecurityContextHolder
                .getContext()
                .getAuthentication();
```

must continue to work.

The fallback:

```java
Object scObj = session.getAttribute(
        SessionAttributeKey.SPRING_SECURITY_CONTEXT.getKey()
);
```

must also continue to work.

Do not replace this with a simplified implementation merely because Spring Security normally provides the authentication.

The legacy fallback may be required by existing application behavior.

---

# 11. Preserve User ID Normalization

If the existing code does:

```java
authentication.getName().toUpperCase()
```

preserve it.

Do not change:

- Case conversion
- Empty string behavior
- Null handling
- Session population

The existing behavior is the contract.

---

# 12. AuthorizationService

Create:

```text
com.aiab.core.security.AuthorizationService
```

Its responsibility is to centralize the existing authorization DAO calls.

Conceptually:

```java
public class AuthorizationService {

    private final AccessAuthorizationDao authDao;

    public boolean isAuthorized(
            String userId,
            PermissionName permissionName) {

        return NumericStringConstants.ZERO.equalsIgnoreCase(
                authDao.isAuthorized(
                        userId,
                        permissionName.getKey()
                )
        );
    }

    public String authorizedLevel(
            String userId,
            PermissionName permissionName) {

        return authDao.authorizedLevel(
                userId,
                permissionName.getKey()
        );
    }
}
```

Use the actual DAO/interface already present in the application.

Do not invent a new database implementation.

---

# 13. Do Not Optimize Authorization Queries

If the existing implementation performs:

```java
authDao.isAuthorized(...)
```

and then:

```java
authDao.authorizedLevel(...)
```

keep the two operations.

Do NOT:

- Combine the SQL
- Cache authorization
- Add new database queries
- Change DAO interfaces unnecessarily
- Change transaction boundaries

Those are separate optimization tasks.

---

# 14. Preserve `COMMON_AUTHORIZED_LEVEL`

This is critical.

The current code sets:

```java
session.setAttribute(
        SessionAttributeKey.COMMON_AUTHORIZED_LEVEL.getKey(),
        "00"
);
```

before checking authorization.

Do not remove this simply because it appears redundant.

After authorization, the existing implementation may set:

```java
session.setAttribute(
        SessionAttributeKey.COMMON_AUTHORIZED_LEVEL.getKey(),
        authDao.authorizedLevel(
                userId,
                permissionName.getKey()
        )
);
```

The centralized implementation must preserve the same behavior.

---

# 15. Permission Failure Behavior

Do not change existing permission failure behavior.

Current behavior may be:

```java
model.addAttribute(
        ModelAttributeKey.ERRORMESSAGE.getKey(),
        "No permission to access Agent Repayment."
);

return VIEW;
```

The refactoring must preserve:

```text
Unauthorized
    ↓
Existing error message
    ↓
Existing Model attribute
    ↓
Existing VIEW
```

Do NOT replace this with:

```text
HTTP 403
```

or:

```text
AccessDeniedException
```

or:

```text
redirect
```

or a new error JSP.

That would be a functional change.

---

# 16. Important Spring MVC Constraint

The existing controllers return:

```java
String
```

and use:

```java
Model
```

for JSP rendering.

A normal:

```java
HandlerInterceptor.preHandle()
```

does not naturally provide the same `Model` semantics as the controller method.

Therefore, do not force the existing permission failure behavior into an interceptor if doing so changes:

```java
model.addAttribute(...)
return VIEW;
```

into a different response mechanism.

The implementation must preserve the existing Spring MVC response contract.

Use the least invasive mechanism compatible with the existing application.

Possible mechanisms include:

- Spring MVC interceptor plus request attributes
- Spring AOP around advice
- A custom controller invocation mechanism
- Another existing application framework mechanism

Choose based on the actual project configuration.

Do not introduce unnecessary framework complexity.

---

# 17. Recommended Execution Flow

The desired flow is:

```text
HTTP request
    ↓
Resolve @RequiresAuthorization
    ↓
No annotation?
    └── Existing controller behavior
    ↓
Annotation exists
    ↓
loginRequired?
    ├── false → skip login check
    └── true
          ↓
    resolveUserId()
          ↓
    userId exists?
       ├── no → existing login redirect
       └── yes
              ↓
       permissionName == NONE?
          ├── yes → controller
          └── no
                ↓
          initialize COMMON_AUTHORIZED_LEVEL
                ↓
          authDao.isAuthorized()
                ↓
          authorized?
             ├── no → existing permission failure
             └── yes
                    ↓
             authorizedLevel()
                    ↓
             set COMMON_AUTHORIZED_LEVEL
                    ↓
             controller
```

---

# 18. Do Not Put Business Logic Into the Authorization Layer

The authorization layer must NOT perform:

```java
agentDao.getAgentInfo(...)
```

or:

```java
agentDao.getAgentDebtSummary(...)
```

or:

```java
agentDao.getAgentRepaymentInfo(...)
```

or:

```java
agentDao.createAgentRepayment(...)
```

These remain controller/service business operations.

The authorization layer should only deal with:

```text
Authentication
Authorization
Authorization context
```

---

# 19. Agent Code Handling

The existing application has another common pattern:

```java
String agtCode = asString(
        session.getAttribute(
                SessionAttributeKey.COMMON_AGENT_CODE.getKey()
        )
);

if (agtCode.isEmpty()) {
    return PageRedirect.REDIRECT.getPath()
            + PageRedirect.AGENT_SEARCH.getPath();
}
```

Do NOT automatically include this inside `RequiresAuthorization`.

Agent context is a separate concern.

The flow may currently be:

```text
Login
 ↓
Agent selected?
 ↓
Permission
 ↓
Business logic
```

Do not assume:

```text
Agent selected
```

is equivalent to:

```text
Authorization
```

---

# 20. Future Agent Annotation

If later investigation confirms that agent-code validation is duplicated everywhere, it can be addressed separately with:

```java
@RequiresAgent
```

But that is outside the initial refactoring.

Do not combine the two refactorings.

---

# 21. Example: AgentRepaymentController

Current:

```java
@GetMapping
public String show(
        HttpSession session,
        Model model) {

    return preparePage(session, model);
}
```

Target:

```java
@RequiresAuthorization(
        permissionName = PermissionName.AGENT_REPAYMENT
)
@GetMapping
public String show(
        HttpSession session,
        Model model) {

    return preparePage(session, model);
}
```

The duplicated authentication/authorization section can then be removed from `preparePage()` **only after the centralized mechanism has been verified to preserve its behavior**.

---

# 22. Preserve Agent Repayment Business Logic

The following must remain unchanged:

```java
agentDao.getAgentInfo(agtCode);
```

```java
agentDao.getAgentDebtSummary(agtCode);
```

```java
agentDao.getAgentRepaymentInfo(agtCode);
```

```java
fromView(info);
```

The following session/model attributes must also remain unchanged:

```text
AGENT_DETAIL_INFO
AGENT_DEBT_SUMMARY
AGENT_REPAYMENT_INFO
REPAYMENT_REQUEST
```

Do not reorganize these as part of the authorization refactoring.

---

# 23. Agent Repayment Save

The existing:

```java
@PostMapping(
        params = {
                "operation=save",
                "_action=upd"
        }
)
```

must remain unchanged.

The following business operation must remain unchanged:

```java
agentDao.createAgentRepayment(...)
```

Do not alter:

- Request conversion
- Return code
- Success message
- Failure message
- Session attributes
- `preparePage()`

Only duplicated authentication/authorization infrastructure should be removed.

---

# 24. Preserve Existing Exception Handling

Do not combine this refactoring with database exception standardization.

If the controller currently has:

```java
catch (Exception e) {
    LOGGER.error(..., e);
    ...
}
```

leave it alone.

If the controller currently allows:

```java
RuntimeException
```

to bubble up, leave it alone.

If a DAO throws:

```java
DataAccessException
```

and the controller catches it, leave it alone.

The new `DatabaseRuntimeException` design is a **separate refactoring**.

---

# 25. BankruptcyController

The Bankruptcy controller has:

```java
@GetMapping
public String show(...) {
    return preparePage(session, model);
}
```

and:

```java
@PostMapping(params = "operation=save")
public String save(...) {
    ...
    return preparePage(session, model);
}
```

Both eventually reach `preparePage()`.

When migrating this controller, make sure authorization does not execute twice.

Incorrect:

```text
GET
 ↓
@RequiresAuthorization
 ↓
preparePage()
 ↓
authorization again
```

Correct:

```text
GET
 ↓
@RequiresAuthorization
 ↓
preparePage()
 ↓
business/page logic only
```

The same applies to POST methods.

---

# 26. Existing `@SecurityAudit`

Do not modify:

```java
@SecurityAudit(
        module = AppModule.AGENT_REPAYMENT,
        action = Operation.VIEW
)
```

`@SecurityAudit` and `@RequiresAuthorization` are separate concerns.

Keep both:

```java
@SecurityAudit(...)
@RequiresAuthorization(...)
@GetMapping
```

Do not merge them into one annotation.

---

# 27. Controllers Without New Annotation

This is a major migration requirement.

A controller that has not yet been migrated must continue using its existing logic.

Example:

```text
Controller A
    ↓
No @RequiresAuthorization
    ↓
Existing implementation
```

Do not globally force every controller through the new authorization mechanism.

This allows gradual migration.

---

# 28. Migration Strategy

Do not modify every controller at once.

## Phase 1 — Infrastructure

Create:

```text
RequiresAuthorization
UserContextResolver
AuthorizationService
Authorization mechanism
```

No controller changes yet.

---

## Phase 2 — One representative controller

Start with:

```text
AgentRepaymentController
```

It contains:

- Login handling
- Agent handling
- Permission check
- Authorized level
- Business logic
- Exception handling

This is a good representative case.

---

## Phase 3 — Verify

Test:

```text
Authenticated + authorized
Authenticated + unauthorized
Unauthenticated
No agent code
Database exception
Business exception
```

Compare behavior before and after.

---

## Phase 4 — Second controller

Migrate:

```text
BankruptcyController
```

This verifies that the solution works when multiple controller methods eventually call the same page-preparation method.

---

## Phase 5 — Incremental migration

Migrate other controllers individually.

For each controller:

1. Identify authentication logic.
2. Identify authorization logic.
3. Identify agent-context logic.
4. Identify business logic.
5. Move only common authentication/authorization.
6. Leave business logic untouched.
7. Test before/after behavior.

---

# 29. Before/After Behavior Matrix

Every migrated controller must be tested against this matrix.

| Scenario | Expected behavior |
|---|---|
| No annotation | Existing behavior |
| Public page | Existing behavior |
| Login required + authenticated | Controller executes |
| Login required + unauthenticated | Existing login redirect |
| Permission required + authorized | Controller executes |
| Permission required + unauthorized | Existing error + existing view |
| Agent code missing | Existing agent-search redirect |
| DAO returns failure code | Existing handling |
| DAO throws exception | Existing handling |
| Business exception | Existing handling |

---

# 30. No Double Authorization

The migration must ensure that authorization is performed exactly once per controller invocation.

Do not leave:

```java
authDao.isAuthorized(...)
```

inside `preparePage()` after adding:

```java
@RequiresAuthorization(...)
```

unless the old call is intentionally required for a separate business reason.

The goal is:

```text
One authorization requirement
        ↓
One authorization check
```

---

# 31. Permission Levels

Do not automatically treat `authorizedLevel()` as a permission restriction.

The existing code has two concepts:

```java
authDao.isAuthorized(...)
```

means:

> Can the user access this function?

while:

```java
authDao.authorizedLevel(...)
```

means:

> What authorization level does this user have?

These should remain separate.

Initially:

```java
@RequiresAuthorization(
        permissionName = PermissionName.AGENT_REPAYMENT
)
```

should trigger the existing authorization behavior.

Only use:

```java
permissionLevels = ...
```

when there is confirmed existing business behavior that actually restricts access based on authorization level.

---

# 32. Permission Level Annotation Support

The annotation may support:

```java
PermissionLevel[] permissionLevels() default {};
```

but this should not be used to redesign existing permission behavior.

If an existing controller merely stores:

```java
COMMON_AUTHORIZED_LEVEL
```

then preserve that behavior.

Do not suddenly reject the request based on the level.

---

# 33. Model Error Handling

Existing code such as:

```java
model.addAttribute(
        ModelAttributeKey.ERRORMESSAGE.getKey(),
        "No permission to access Agent Repayment."
);
```

must continue to produce the same JSP behavior.

Do not replace it with:

```java
throw new AccessDeniedException(...)
```

unless the application already uses such a mechanism and it can be proven to produce the exact same response.

---

# 34. Redirect Behavior

Preserve existing redirects exactly.

For unauthenticated users:

```java
PageRedirect.REDIRECT.getPath()
        + PageRedirect.LOGIN.getPath()
```

must remain equivalent.

For missing agent context:

```java
PageRedirect.REDIRECT.getPath()
        + PageRedirect.AGENT_SEARCH.getPath()
```

must remain equivalent.

Do not change redirects to HTTP 401/403 responses.

---

# 35. Session Behavior

Do not change:

```text
COMMON_USER_ID
COMMON_AGENT_CODE
COMMON_AUTHORIZED_LEVEL
COMMON_MESSAGES
COMMON_LOCK_BY
```

or any existing session attributes.

The centralized authorization mechanism may populate existing common authorization attributes, but must use the same keys and values.

---

# 36. Logging

Do not change logging as part of this refactoring.

For example:

```java
LOGGER.error(
        "Error loading repayment page",
        e
);
```

must remain semantically equivalent.

The separate error trace ID enhancement should be implemented independently.

---

# 37. Error Trace ID

The application may later introduce a centralized runtime exception handler that generates an error trace ID.

That mechanism should be separate from this authorization refactoring.

Conceptually:

```text
Unhandled RuntimeException
        ↓
Global exception handler
        ↓
Generate trace ID
        ↓
Log:
traceId + exception + stack trace
        ↓
Error JSP:
System error
Error reference: ABC12345
```

Do not implement this as part of the authorization change unless explicitly requested.

---

# 38. Database Runtime Exception

Likewise, the planned:

```java
DatabaseRuntimeException
```

should be handled separately.

The database exception refactoring may eventually provide:

```text
SQL
Parameters
Original exception
```

but this authorization refactoring must not change the current database exception behavior.

---

# 39. Code Quality Requirements

The implementation should:

- Follow existing project Java version
- Follow existing Spring version
- Follow existing dependency injection style
- Follow existing naming conventions
- Use constructor injection if that is already the project standard
- Avoid unnecessary new dependencies
- Avoid unnecessary framework changes
- Avoid static global state
- Avoid duplicate authorization code
- Avoid duplicated `resolveUserId()` implementations

---

# 40. Do Not Perform Unrelated Cleanup

Do not use this refactoring as an opportunity to:

- Rename all controllers
- Rename DAO classes
- Rewrite JSPs
- Convert JSP to REST
- Convert Spring MVC to Spring Boot
- Replace Spring Security
- Rewrite the DAO layer
- Introduce repositories
- Introduce a new service architecture everywhere
- Change exception architecture
- Change logging architecture
- Change database access technology
- Optimize SQL
- Change session architecture

Keep the scope strictly controlled.

---

# 41. Acceptance Criteria

The implementation is accepted only if all of the following are true.

## Architecture

- Shared authorization code is under `core`.
- `commission` and `hccss` can reuse it.
- No duplicate shared authorization implementation exists in either application.

## Annotation

- `@RequiresAuthorization` supports login-only pages.
- `@RequiresAuthorization` supports permission-required pages.
- Pages without the annotation retain existing behavior.
- Method-level annotation overrides class-level annotation.

## Authentication

- Existing `resolveUserId()` behavior is preserved.
- Existing session lookup is preserved.
- Existing Spring Security lookup is preserved.
- Existing user ID normalization is preserved.
- Existing login redirect is preserved.

## Authorization

- Existing `authDao.isAuthorized()` behavior is preserved.
- Existing `authDao.authorizedLevel()` behavior is preserved.
- Existing `COMMON_AUTHORIZED_LEVEL` behavior is preserved.
- Existing permission failure behavior is preserved.
- Existing error messages are preserved.
- Existing view names are preserved.

## Business logic

- No business logic is changed.
- Existing DAO calls remain unchanged.
- Existing request handling remains unchanged.
- Existing return codes remain unchanged.
- Existing session/model behavior remains unchanged.

## Exceptions

- Existing exception handling remains unchanged.
- Database exception behavior remains unchanged.
- Runtime exception behavior remains unchanged.

## Audit

- Existing `@SecurityAudit` annotations remain unchanged.

---

# 42. Final Target Example

The final controller should eventually look more like:

```java
@SecurityAudit(
        module = AppModule.AGENT_REPAYMENT,
        action = Operation.VIEW
)
@RequiresAuthorization(
        permissionName = PermissionName.AGENT_REPAYMENT
)
@GetMapping
public String show(
        HttpSession session,
        Model model) {

    return preparePage(session, model);
}
```

instead of:

```java
@GetMapping
public String show(
        HttpSession session,
        Model model) {

    String userId = resolveUserId(session);

    if (userId.isEmpty()) {
        return PageRedirect.REDIRECT.getPath()
                + PageRedirect.LOGIN.getPath();
    }

    String agtCode = asString(
            session.getAttribute(
                    SessionAttributeKey.COMMON_AGENT_CODE.getKey()
            )
    );

    if (agtCode.isEmpty()) {
        return PageRedirect.REDIRECT.getPath()
                + PageRedirect.AGENT_SEARCH.getPath();
    }

    try {
        session.setAttribute(
                SessionAttributeKey.COMMON_AUTHORIZED_LEVEL.getKey(),
                "00"
        );

        if (!NumericStringConstants.ZERO.equalsIgnoreCase(
                authDao.isAuthorized(
                        userId,
                        PermissionName.AGENT_REPAYMENT.getKey()
                )
        )) {

            model.addAttribute(
                    ModelAttributeKey.ERRORMESSAGE.getKey(),
                    "No permission to access Agent Repayment."
            );

            return VIEW;
        }

        session.setAttribute(
                SessionAttributeKey.COMMON_AUTHORIZED_LEVEL.getKey(),
                authDao.authorizedLevel(
                        userId,
                        PermissionName.AGENT_REPAYMENT.getKey()
                )
        );

        // Business logic...

    } catch (Exception e) {
        // Existing handling...
    }

    return VIEW;
}
```

The **business part stays in the controller**.

The common infrastructure becomes responsible for:

```text
Authentication
Authorization
Authorization context
```

while the controller remains responsible for:

```text
Agent context
Business operations
Page preparation
Model population
Session business state
Success/failure messages
Existing exception behavior
```

---

# 43. Guiding Principle

The final design should follow this rule:

> **Declare common requirements with annotations, centralize only the common enforcement, and leave business behavior exactly where it is.**

In particular:

```text
@RequiresAuthorization
        ↓
"Does this request need authentication/authorization?"

Controller
        ↓
"What does this page actually do?"
```

This gives a gradual migration path rather than a risky rewrite of the legacy application.
