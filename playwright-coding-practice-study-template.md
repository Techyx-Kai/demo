# Playwright Coding Practice Study & Template Generation Specification

## 1. Purpose

Study the existing Playwright test implementation in this repository and learn **how the project is actually written**, rather than applying generic Playwright best practices.

The goal is to produce a reusable, structured Playwright testing template that can be followed when creating tests for other application modules.

The generated template must preserve the project's existing coding style, structure, naming conventions, test flow, screenshots, form handling, page interaction patterns, assertions, and directory organization.

This is a **pattern extraction and standardization exercise**, not a request to rewrite the existing tests.

---

# 2. Primary Objective

Analyze the existing Playwright tests and answer:

> "How does this project write Playwright tests?"

Then produce a documented coding pattern that can be applied to another module.

The output should allow a developer to say:

> "I need to create Playwright tests for Module X."

and then follow the documented structure without inventing a new testing style.

---

# 3. Important Principle

## Learn the existing project before proposing changes

Do NOT assume the project should follow generic Playwright examples.

Do NOT automatically introduce:

- A new Page Object Model
- A new fixture architecture
- A new locator strategy
- A new folder structure
- A new assertion style
- A new screenshot strategy
- A new test-data strategy
- A new naming convention
- A new reporting mechanism

unless the existing project already uses those patterns.

The existing codebase is the source of truth.

If the existing project has something that is technically unconventional but consistently used, document it as the project's current practice.

---

# 4. Study Scope

Inspect the Playwright implementation comprehensively.

Study at least the following:

```text
Playwright configuration
        ↓
Directory structure
        ↓
Test files
        ↓
Fixtures
        ↓
Page objects / helper classes
        ↓
Test data
        ↓
Selectors / locators
        ↓
Navigation
        ↓
Forms
        ↓
Assertions
        ↓
Screenshots
        ↓
Authentication
        ↓
Error handling
        ↓
Test grouping
        ↓
Reporting
```

Do not study only one test file.

Identify patterns across multiple modules where possible.

---

# 5. Step 1 — Map the Directory Structure

First inspect the complete Playwright-related directory structure.

Document:

```text
Root
├── tests/
├── pages/
├── fixtures/
├── utils/
├── data/
├── screenshots/
├── reports/
└── ...
```

Use the **actual directory names** from the repository.

Do not invent names.

For each directory, document:

| Directory | Purpose | Examples |
|---|---|---|
| `tests` | Test scenarios | Existing test files |
| `pages` | Page interaction logic | Existing page classes |
| `fixtures` | Shared setup | Existing fixtures |
| `data` | Test data | Existing files |
| `screenshots` | Evidence | Existing screenshot files |

If a directory does not exist, do not recommend creating it unless there is a clear existing pattern requiring it.

---

# 6. Step 2 — Study File Naming

Inspect how existing files are named.

Document patterns such as:

```text
<module>.spec.ts
<module>.test.ts
<module>Page.ts
<module>Fixture.ts
```

Determine:

- Naming convention
- Capitalization
- Singular/plural usage
- Module naming
- Page naming
- Fixture naming
- Helper naming
- Test-data naming

Example:

```text
agentRepayment.spec.ts
AgentRepaymentPage.ts
```

If the project actually uses another convention, follow that instead.

---

# 7. Step 3 — Study Test Structure

Analyze how an existing test is structured.

Identify:

```text
describe
    ↓
beforeEach / beforeAll
    ↓
test
    ↓
navigation
    ↓
precondition
    ↓
form interaction
    ↓
submission
    ↓
assertion
    ↓
screenshot
```

Document the actual order used by the project.

Do not rearrange the steps simply because another ordering is considered more modern.

---

# 8. Step 4 — Study Test Naming

Analyze how tests are named.

Determine whether the project uses:

```typescript
test('should save agent repayment', ...)
```

or:

```typescript
test('Save Agent Repayment', ...)
```

or another pattern.

Document:

- `describe()` naming
- `test()` naming
- Positive scenario naming
- Negative scenario naming
- Validation scenario naming
- Permission scenario naming
- Error scenario naming

The template must reproduce the same naming style.

---

# 9. Step 5 — Study Test Flow

This is one of the most important parts.

For representative tests, document the exact execution flow.

Example:

```text
1. Open application
2. Login
3. Select agent
4. Navigate to Agent Repayment
5. Verify page
6. Fill form
7. Take screenshot
8. Submit
9. Verify success message
10. Take final screenshot
```

Do not summarize this too aggressively.

The purpose is to capture the developer's actual testing methodology.

---

# 10. Step 6 — Study Screenshots

Screenshots are part of the project's testing practice and must be studied carefully.

Identify:

- When screenshots are taken
- Before or after an action
- Before form submission
- After form submission
- On successful completion
- On validation failure
- On unexpected failure
- Screenshot naming
- Screenshot directory
- Screenshot path
- Whether screenshots are attached to reports
- Whether screenshots are mandatory for every step

Document the exact pattern.

Example:

```typescript
await page.screenshot({
    path: 'screenshots/agent-repayment/01-page-loaded.png'
});
```

If the existing project uses:

```typescript
await expect(page).toHaveScreenshot(...)
```

document that instead.

Do not replace one approach with another.

---

# 11. Screenshot Naming Convention

Determine whether screenshot names contain:

- Sequence number
- Module
- Page
- Action
- Expected result
- Scenario

For example:

```text
01_login.png
02_agent_search.png
03_repayment_form.png
04_repayment_success.png
```

If this pattern exists, the generated template must use the same structure.

---

# 12. Step Documentation

Study whether the test code uses comments or helper methods to represent business steps.

Examples:

```typescript
// Login
// Search Agent
// Open Repayment
// Enter repayment details
// Submit
// Verify success
```

or:

```typescript
await loginPage.login(...)
await agentPage.search(...)
await repaymentPage.create(...)
```

Determine which style the project uses.

Do not introduce a new style.

---

# 13. Step Numbering

Determine whether steps are explicitly numbered.

For example:

```text
Step 1
Step 2
Step 3
```

or:

```typescript
test.step('Login', async () => {
    ...
});
```

or no explicit numbering.

Document the existing pattern.

If `test.step()` is used, capture:

- Step naming
- Nesting
- Screenshot placement
- Assertions inside steps
- Whether every action is wrapped

---

# 14. Form Structure Study

The existing application uses server-rendered/JSP-style forms and possibly complex legacy form structures.

Study how the Playwright tests interact with forms.

For each representative form, identify:

```text
Page
 ↓
Form
 ├── Text input
 ├── Select
 ├── Radio
 ├── Checkbox
 ├── Date
 ├── Hidden field
 ├── Button
 └── Dynamic field
```

Document how each is located and manipulated.

---

# 15. Input Locator Pattern

Determine whether the existing tests use:

```typescript
page.locator('#fieldId')
```

or:

```typescript
page.getByRole(...)
```

or:

```typescript
page.getByLabel(...)
```

or:

```typescript
page.locator('[name="field"]')
```

or a combination.

The output must explicitly document the project's locator priority.

For example:

```text
1. Existing project-specific selector
2. ID
3. Name
4. Label
5. Role
6. CSS/XPath only when necessary
```

Do not assume this order.

Derive it from actual code.

---

# 16. Legacy HTML / JSP Considerations

Pay special attention to legacy HTML patterns.

Study:

- IDs containing underscores
- IDs containing dynamic values
- `<input>`
- `<select>`
- `<textarea>`
- Hidden inputs
- Form names
- Form actions
- Submit buttons
- Multiple forms on one page
- JSP-generated IDs
- Dynamic row IDs
- Indexed form fields

For example:

```text
unlockRec1
unlockRec2
unlockRec3
```

Determine how the existing Playwright code handles these fields.

The template should provide a consistent pattern for dynamic fields.

---

# 17. Form Field Mapping

For every representative form, create a mapping:

| Business Field | HTML Locator | Playwright Pattern | Data Source |
|---|---|---|---|
| Agent Code | Actual selector | Existing pattern | Existing test data |
| Amount | Actual selector | Existing pattern | Existing test data |
| Date | Actual selector | Existing pattern | Existing test data |
| Action | Actual selector | Existing pattern | Existing test data |

This is important because the goal is to replicate the project's actual form-testing method.

---

# 18. Select / Dropdown Pattern

Study how dropdowns are handled.

Determine whether the project uses:

```typescript
selectOption()
```

or clicking and selecting an option manually.

Document:

- Selector strategy
- Option value vs label
- Handling of default values
- Validation
- Screenshot timing

Do not introduce a different method without evidence.

---

# 19. Date Field Pattern

Study how date fields are populated.

Determine whether the project uses:

```typescript
fill()
```

or:

```typescript
pressSequentially()
```

or JavaScript evaluation.

Document:

- Date format
- Locale
- Calendar widget handling
- Validation
- Screenshot behavior

This is especially important for legacy applications.

---

# 20. Dynamic Rows

If forms contain dynamic rows, study how the existing tests handle:

```text
row1
row2
row3
...
```

Determine:

- How rows are located
- Whether row indexes are generated
- Whether loops are used
- How values are inserted
- How row-specific buttons are located
- How row-specific assertions are made

Create a reusable pattern.

Example:

```typescript
for (let i = 1; i <= rowCount; i++) {
    await page.locator(`#field_${i}`).fill(...);
}
```

Only use this example if it matches the actual repository style.

---

# 21. Navigation Pattern

Study how tests navigate.

Determine whether they use:

```typescript
await page.goto(...)
```

or:

```typescript
await page.click(...)
```

or:

```typescript
await page.getByRole(...).click()
```

or a helper method.

Document:

```text
Login
→ Landing page
→ Menu
→ Module
→ Page
```

Capture how URLs are handled.

---

# 22. URL Validation

Study whether tests validate:

```typescript
await expect(page).toHaveURL(...)
```

or rely on:

```typescript
page.waitForURL(...)
```

or use page content instead.

Document the existing pattern.

Do not add URL assertions everywhere if the project does not currently use them.

---

# 23. Wait Strategy

This is critical for understanding the project's actual Playwright practice.

Identify use of:

```typescript
waitForLoadState()
waitForURL()
waitForSelector()
waitForTimeout()
locator.waitFor()
expect(...).toBeVisible()
```

Document:

- What is normally waited for
- Whether explicit timeouts are common
- Whether network idle is used
- Whether fixed waits are used
- Where waits are placed

Do not automatically remove existing waits during the study.

The goal is to learn the project's current pattern first.

---

# 24. Assertions

Study exactly how assertions are performed.

Identify:

```typescript
toBeVisible()
toHaveText()
toContainText()
toHaveValue()
toBeChecked()
toBeEnabled()
toHaveURL()
```

Document:

- What gets asserted
- When assertions happen
- Whether each step has an assertion
- Success message validation
- Error message validation
- Form validation
- Page title validation
- Table validation

---

# 25. Business-Level Assertions

Prioritize understanding what the existing project considers a successful test.

For example:

```text
Form submitted
    ↓
Return message appears
    ↓
Message matches expected text
```

or:

```text
Submit
    ↓
Page reloads
    ↓
Record appears
```

Document the actual business verification pattern.

Do not replace business assertions with technical assertions merely because they are easier.

---

# 26. Negative Test Pattern

Study existing negative tests.

Examples:

```text
Missing mandatory field
Invalid date
Invalid amount
Unauthorized user
Duplicate record
Database failure
Invalid agent
```

For each negative test, document:

- Setup
- Action
- Expected error
- Screenshot
- Assertion
- Cleanup

---

# 27. Validation Message Pattern

Determine how validation messages are checked.

Examples:

```typescript
await expect(page.locator(...))
    .toHaveText('Please input send date');
```

or:

```typescript
await expect(page)
    .toContainText('Please input send date');
```

Document the exact project pattern.

---

# 28. Authentication Pattern

Study how authentication is handled.

Determine whether the project:

- Logs in for every test
- Uses a shared authenticated state
- Uses fixtures
- Uses cookies
- Uses storage state
- Uses a helper
- Uses a test account
- Uses environment variables

Document the actual approach.

Do not expose credentials in the generated documentation.

Use placeholders such as:

```text
TEST_USERNAME
TEST_PASSWORD
```

---

# 29. Test Data Pattern

Study where test data comes from.

Possible patterns:

```text
Hardcoded
JSON
CSV
Environment variables
Fixtures
Database
Factory/helper
```

Determine:

- Data file location
- Naming convention
- Data structure
- Whether data is reused
- Whether data is generated dynamically

The template should follow the existing pattern.

---

# 30. Fixtures

If fixtures are used, study:

```typescript
test.extend(...)
```

and document:

- Fixture location
- Fixture naming
- Fixture scope
- Dependencies
- Page objects exposed
- Authentication setup
- Cleanup

Do not introduce fixtures if the existing project does not use them.

---

# 31. Page Object Pattern

Determine whether the repository uses Page Objects.

If yes, document:

```text
Page object location
Page object naming
Constructor pattern
Locator declaration
Methods
Assertions
Navigation
```

For example:

```typescript
export class AgentRepaymentPage {
    readonly agentCode;
    readonly saveButton;

    constructor(private page: Page) {
        ...
    }

    async fillForm(...) {
        ...
    }

    async save() {
        ...
    }
}
```

But do not assume this exact structure.

Extract the actual pattern from the repository.

---

# 32. Helper Methods

Study repeated helpers.

Identify:

- Login helpers
- Navigation helpers
- Form helpers
- Screenshot helpers
- Data helpers
- Assertion helpers
- Cleanup helpers

Determine where helpers are located.

Do not create a new helper for every repeated line automatically.

The goal is to understand the project's abstraction level.

---

# 33. Test Granularity

Determine whether the project prefers:

```text
One test = one complete business flow
```

or:

```text
One test = one small action
```

or:

```text
One test = one scenario
```

Document this explicitly.

This will determine how future module tests should be structured.

---

# 34. Test Independence

Study whether tests depend on previous tests.

Determine whether the project:

```text
creates data → tests it → deletes data
```

or:

```text
uses existing test data
```

or:

```text
tests are independent
```

Do not change the existing test dependency model during the study.

Document it so that future tests follow the same expectations.

---

# 35. Cleanup

Study whether tests perform:

```text
Delete
Rollback
Logout
Reset form
Database cleanup
Session cleanup
```

Document when cleanup occurs.

---

# 36. Error Handling

Study how Playwright failures are handled.

Determine whether the project uses:

```typescript
try/catch
```

custom logging, screenshots, or Playwright's built-in reporting.

Document the existing pattern.

Do not swallow test failures.

---

# 37. Screenshot + Failure Evidence

Determine whether screenshots are:

```text
Always captured
Captured at business checkpoints
Captured only on failure
Captured both manually and automatically
```

Document the exact pattern.

If the project captures screenshots manually at important steps, preserve that behavior in the template.

---

# 38. Console / Network Logging

Check whether the existing tests capture:

```text
console
network
request
response
browser errors
```

If present, document the pattern.

If absent, do not introduce it merely as a recommendation.

---

# 39. Configuration

Study:

```text
playwright.config.*
```

Document:

- `testDir`
- `baseURL`
- `projects`
- Browser selection
- Retries
- Workers
- Timeout
- Expect timeout
- Reporter
- Screenshot configuration
- Video configuration
- Trace configuration
- Storage state
- Web server

The generated template must respect the existing configuration.

---

# 40. Environment Variables

Document how environment-specific values are handled.

Examples:

```text
BASE_URL
USERNAME
PASSWORD
ENVIRONMENT
```

Do not put real secrets into the generated template.

Use placeholders.

---

# 41. Browser / Project Structure

If the repository uses multiple projects:

```text
chromium
firefox
webkit
mobile
```

document how tests are selected and whether all modules run against all projects.

---

# 42. Reporting

Study the existing reporter configuration.

Determine whether the project uses:

```text
HTML
JUnit
JSON
Allure
Custom reporter
```

Document:

- Report directory
- Screenshot attachment
- Trace attachment
- Test naming
- Failure evidence

---

# 43. Study Multiple Modules

Do not generate the template from only one module.

Select at least:

1. One simple module
2. One form-heavy module
3. One module with validation
4. One module with dynamic fields
5. One module with navigation complexity

Compare their implementations.

Identify:

```text
COMMON PATTERN
```

versus:

```text
MODULE-SPECIFIC PATTERN
```

Only the common pattern should become part of the standard template.

---

# 44. Pattern Classification

For every observed implementation, classify it as:

## A. Standard project pattern

Used consistently across multiple modules.

Example:

```text
Every module takes a screenshot after submit.
```

This belongs in the template.

## B. Module-specific behavior

Only required by one module.

Example:

```text
Bankruptcy has a draft object in session.
```

This should NOT become a universal template rule.

## C. Legacy exception

Used in one old test because of a special application behavior.

Document it but do not standardize it.

---

# 45. Extract Coding Conventions

Produce a section describing:

```text
Naming
Indentation
Quotes
Semicolons
Async/await style
Locator style
Assertion style
Function naming
Class naming
Comment style
Step naming
Screenshot naming
Directory naming
```

Use examples from the actual repository.

---

# 46. Extract Test Lifecycle

Produce a standard lifecycle such as:

```text
1. Test setup
2. Authentication
3. Navigate
4. Establish module context
5. Verify page
6. Enter data
7. Screenshot
8. Submit
9. Verify result
10. Screenshot
11. Cleanup
```

Only include steps actually supported by the repository.

---

# 47. Generate the Standard Template

After studying the repository, create a generic template.

Example structure:

```text
tests/
└── <module>/
    ├── <module>.spec.ts
    ├── <module>.page.ts
    └── ...
```

Use the **actual repository structure** instead of blindly using this example.

---

# 48. Generic Test Template

Generate a template using placeholders.

Example:

```typescript
test.describe('<Module Name>', () => {

    test('<business scenario>', async ({ page }) => {

        // Step 1 - Login
        ...

        // Step 2 - Navigate
        ...

        // Step 3 - Verify page
        ...

        // Step 4 - Fill form
        ...

        // Step 5 - Screenshot
        ...

        // Step 6 - Submit
        ...

        // Step 7 - Verify result
        ...

        // Step 8 - Screenshot
        ...
    });

});
```

The exact syntax must follow the repository's actual style.

---

# 49. Generic Form Template

Create a reusable form-testing template:

```text
1. Open page
2. Verify page/form
3. Populate required fields
4. Populate optional fields
5. Handle dropdowns
6. Handle dates
7. Handle dynamic rows
8. Verify values
9. Capture screenshot
10. Submit
11. Verify result
12. Capture screenshot
```

Adapt this to the actual project's patterns.

---

# 50. Generic Negative Test Template

Create:

```text
1. Open page
2. Populate minimum required data
3. Intentionally omit/alter target field
4. Submit
5. Verify expected validation/error
6. Capture screenshot
```

Use the project's actual assertion and screenshot style.

---

# 51. Generic CRUD Template

If the existing repository contains CRUD tests, identify the pattern.

Document:

```text
Create
 ↓
Verify
 ↓
Read
 ↓
Update
 ↓
Verify
 ↓
Delete
 ↓
Verify
```

Do not assume all modules use full CRUD.

---

# 52. Generic Module Template

The final output should include a section like:

```text
MODULE: <MODULE_NAME>

Purpose:
<description>

Directory:
<actual project directory>

Test file:
<actual naming convention>

Page object:
<actual naming convention>

Authentication:
<project pattern>

Navigation:
<project pattern>

Form:
<project pattern>

Screenshot checkpoints:
<project pattern>

Assertions:
<project pattern>

Cleanup:
<project pattern>
```

---

# 53. New Module Checklist

Create a checklist developers can use before creating a new Playwright module.

## Discovery

- [ ] Identify module URL/navigation
- [ ] Identify test directory
- [ ] Identify existing similar module
- [ ] Identify page/form structure
- [ ] Identify required authentication
- [ ] Identify test data
- [ ] Identify expected success message
- [ ] Identify expected validation messages

## Implementation

- [ ] Follow existing test naming
- [ ] Follow existing directory structure
- [ ] Follow existing locator pattern
- [ ] Follow existing form pattern
- [ ] Follow existing screenshot pattern
- [ ] Follow existing assertion pattern
- [ ] Follow existing fixture pattern
- [ ] Follow existing helper pattern

## Verification

- [ ] Positive scenario
- [ ] Negative scenario where applicable
- [ ] Validation scenario where applicable
- [ ] Screenshot checkpoints
- [ ] Expected result assertion
- [ ] Cleanup

---

# 54. Do Not Over-Abstract

When creating the template, avoid abstraction for abstraction's sake.

Do not automatically convert:

```typescript
await page.locator('#name').fill('ABC');
await page.locator('#amount').fill('100');
```

into multiple helper methods unless the repository consistently does so.

The purpose is to reproduce the project's coding practice, not to maximize abstraction.

---

# 55. Do Not Rewrite Existing Tests

The study phase must be read-only.

Do not:

- Rewrite existing tests
- Rename existing files
- Move directories
- Change selectors
- Change waits
- Change assertions
- Remove screenshots
- Introduce Page Objects
- Introduce fixtures
- Refactor helpers

unless explicitly requested as a separate task.

---

# 56. Comparison Table

At the end of the study, produce a table:

| Pattern | Existing Practice | Standard Template |
|---|---|---|
| Test directory | Actual | Same |
| Test naming | Actual | Same |
| Page object | Actual | Same |
| Login | Actual | Same |
| Navigation | Actual | Same |
| Locator | Actual | Same |
| Form filling | Actual | Same |
| Dropdown | Actual | Same |
| Date | Actual | Same |
| Dynamic fields | Actual | Same |
| Screenshot | Actual | Same |
| Assertion | Actual | Same |
| Error handling | Actual | Same |
| Cleanup | Actual | Same |
| Reporting | Actual | Same |

This table is the bridge between the existing implementation and the new-module template.

---

# 57. Final Deliverables

The study should produce the following documentation.

## 1. Project Structure

```text
Actual Playwright directory tree
```

## 2. Coding Conventions

How the project writes TypeScript/Playwright code.

## 3. Test Lifecycle

The standard sequence of actions.

## 4. Form Pattern

How forms are located, filled, submitted, and verified.

## 5. Screenshot Pattern

When and how screenshots are taken.

## 6. Locator Pattern

How selectors are chosen.

## 7. Assertion Pattern

How expected results are verified.

## 8. Authentication Pattern

How login/session state is handled.

## 9. Fixture/Page Object Pattern

How reusable components are organized.

## 10. New Module Template

A copyable template for another module.

## 11. New Module Checklist

A practical implementation checklist.

---

# 58. Final Instruction to the Studying Agent

When analyzing this Playwright repository:

> **Do not teach me how Playwright should normally be written. Teach yourself how THIS repository writes Playwright.**

Your job is to reverse-engineer the existing testing style.

First determine:

```text
WHAT
    ↓
files exist

HOW
    ↓
tests are structured

WHEN
    ↓
screenshots/assertions/actions occur

WHERE
    ↓
logic belongs

WHY
    ↓
the existing test was structured that way
```

Then create a standardized template that reproduces those practices for new modules.

The final template should feel like it was written by the **same developer who wrote the existing Playwright tests**, not like a generic Playwright tutorial.

---

# 59. Priority Order

When deciding between different patterns found in the repository, use this priority:

```text
1. Existing project convention
2. Existing convention used across multiple modules
3. Existing convention in the closest/similar module
4. Existing framework configuration
5. Playwright best practice
6. Personal preference
```

Project consistency takes precedence over generic recommendations.

---

# 60. Golden Rule

> **Study first. Extract patterns second. Standardize third. Write new tests last.**

Do not start generating new Playwright tests until the existing repository's coding practices, directory structure, form structure, screenshot strategy, locator strategy, assertions, and test flow have been documented.
