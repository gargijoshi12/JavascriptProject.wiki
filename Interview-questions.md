1. Explain your Playwright framework architecture.

Topic: Design patterns, separation of concerns, scalability.
Interview Answer:"A robust Playwright + TypeScript framework follows a layered, modular Page Object Model (POM) architecture to maximize maintainability, readability, and parallel execution. 

Core Layer (/core or /base): Extends Playwright’s test fixture to inject custom behaviors, environment management, API clients, and logger utilities.
Page Object Model Layer (/pages): Encapsulates page locators and actions. Pages inherit from a BasePage that handles common utilities (waits, navigation, screenshot captures).
Component/Fragment Layer (/components): Reusable UI widgets (e.g., Navigation Bar, Modals, Data Grids) composed into pages.
API Layer (/api): Houses API wrapper clients used for fast test-data seeding and state setup (authentication via storage state).
Fixtures Layer (/fixtures): Leverages Playwright’s built-in test fixtures for dependency injection (injecting authenticated users, db clients, or configured page objects directly into tests).
Configuration & Support (playwright.config.ts, /utils, /types): Centralizes timeouts, reporters (Allure, HTML), projects (cross-browser, mobile viewports), and TypeScript custom interfaces."


2. Why Playwright over Selenium?

Topic: Execution speed, reliability, native modern web features.
Interview Answer:"Playwright was built from the ground up for modern web apps, outperforming Selenium in several key areas:

Auto-Waiting: Playwright automatically waits for elements to be actionable (visible, stable, enabled) before performing actions, drastically reducing flaky explicit/implicit waits.
Architecture & Speed: Selenium uses the WebDriver wire protocol (HTTP requests over JSON), whereas Playwright communicates directly with browser binaries via WebSockets (Chrome DevTools Protocol / CDP), resulting in faster execution.
Multi-Tab, Multi-Origin & Contexts: Playwright supports isolated BrowserContexts natively, allowing lightning-fast parallel test runs without cookie/session bleed, whereas Selenium requires opening new driver instances.
Network Interception & Mocking: Playwright has first-class network mocking, stubbing, routing, and HAR recording capabilities out-of-the-box.
Modern Locators: Built-in semantic locators (getByRole, getByText, getByLabel) encourage accessible testing best practices."


3. Explain Browser vs BrowserContext vs Page.

Topic: Playwright execution hierarchy and isolation.
Interview Answer:Browser: Represents the browser instance launched by Playwright (e.g., Chromium, Firefox, WebKit). Typically launched once per worker process (or shared across workers depending on configuration).
BrowserContext: An isolated, incognito-like profile created within a browser. It maintains its own cookies, cache, storage, and permissions. Multiple contexts can run inside a single browser instance simultaneously with complete session isolation.
Page: A single tab or window within a BrowserContext. A context can contain multiple pages. 
Interview Pro-Tip: We leverage BrowserContext heavily for multi-user scenarios (e.g., testing chat or admin-vs-user interactions) or parallel test isolation without incurring the overhead of launching a brand-new browser binary."


4. Explain Playwright auto-waiting.

Topic: Elimination of flaky hardcoded sleeps (setTimeout).
Interview Answer:"Playwright performs a series of actionable checks before executing any interaction (like .click() or .fill()). Before clicking, Playwright ensures the element is:

Attached to the DOM.
Visible (not hidden, display: none, or opacity: 0).
Stable (not animating or moving).
Receives events (not obscured by another element like a toast or modal backdrop).
Enabled (not disabled).

This means developers rarely need to write custom waitForSelector or sleep statements. If conditions aren't met within the timeout (default 30s), it fails with a clear actionability error."


5. How do you handle flaky tests?

Topic: Root cause analysis, retries, auto-waiting, network stability.
Interview Answer:"Flakiness is tackled systematically through a 4-pillar approach:

Root-Cause Elimination (Architecture): Avoid hardcoded page.waitForTimeout() sleeps. Use strict semantic locators and rely on Playwright's auto-waiting.
Network Synchronization: Wait for API responses (page.waitForResponse()) or network idle states rather than assuming UI renders instantly after clicks.
Test Isolation: Ensure tests clean up after themselves and do not rely on state left by previous tests.
Framework Configuration: Configure retries (retries: 2 in CI) in playwright.config.ts to catch transient network blips, combined with robust CI reporting (Allure or Playwright HTML report with trace viewer on failure)."


6. How do you run tests in parallel?

Topic: Worker management, configuration, test isolation.
Interview Answer:"Playwright runs tests in parallel at two levels:

Worker Level: Playwright spins up multiple OS processes (workers). Tests across different files run in separate workers by default.
Test Level (test.describe.parallel): Tests within the same file can also run in parallel if explicitly enabled (though state sharing must be avoided).
Configuration: Configured via playwright.config.ts using fullyParallel: true and setting workers: '50%' or specific numbers based on CI runner CPU cores.
Isolation: Because each worker gets its own isolated BrowserContext, parallel tests never interfere with each other's cookies, local storage, or user sessions."


7. How do you make tests independent?

Topic: Test atomicity, data setup, cleanup.
Interview Answer:"To ensure tests can run in any order or in parallel without failure:

API-Driven Setup: Instead of UI-clicking through signup flows for every test, use API requests in beforeEach or custom fixtures to seed required user state and test data instantly.
Unique Test Data: Generate dynamic unique identifiers (e.g., using UUIDs or timestamps like test-user-${Date.now()}@test.com) for emails, usernames, or database records to avoid collisions.
Dedicated Contexts: Each test receives a fresh BrowserContext and Page, ensuring zero shared browser state.
Independent Teardown: Clean up created database records or resources using API calls in test.afterEach hooks."


8. How do you handle authentication?

Topic: State reuse, storageState, global setup.
Interview Answer:"Logging in via UI for every test is slow and fragile. We handle authentication using Playwright’s storageState feature:

Global Setup / Auth Script: Write a standalone script or test project that performs login once via UI or API.
Save State: Capture cookies and local storage and save them to a JSON file (e.g., playwright/.auth/user.json).
Reuse State: In playwright.config.ts, configure projects to use this storageState file, or load it inside custom test fixtures (storageState: 'playwright/.auth/admin.json').
Result: Tests instantly boot up already authenticated, skipping the login screen and saving massive execution time."


9. How do you use fixtures?

Topic: Dependency injection, custom test extenders, setup/teardown.
Interview Answer:"Playwright fixtures are based on dependency injection and replace traditional hooks (beforeEach/afterEach).

Custom Fixtures: We extend Playwright’s base test object using base.extend<MyFixtures>().
Example Use Case: Creating a fixture that automatically logs in an admin user, instantiates all necessary Page Objects, and provides them directly to the test function signature:const test = base.extend<{ adminPage: AdminDashboardPage }>({
  adminPage: async ({ page }, use) => {
    // Setup: Login & navigate
    await page.goto('/admin');
    const adminDashboard = new AdminDashboardPage(page);
    await use(adminDashboard); // Provide to test
    // Teardown (if needed): cleanup data
  }
});


Benefits: Clean test files, automatic teardown execution, and modularity."


10. How do you perform API-based test-data setup?

Topic: Hybrid testing, request fixture, speed optimization.
Interview Answer:"Relying on the UI for setup makes tests slow and brittle. We use Playwright’s built-in request fixture (APIRequestContext) to seed data:

Send POST/PUT requests directly to backend REST/GraphQL endpoints in beforeEach or custom fixtures to create entities (e.g., orders, products, users).
Pass the created resource IDs or tokens directly into the test context or Page Object.
Clean up records via API calls in teardown hooks.

Why: It cuts test execution time by 70% and isolates UI tests strictly to UI validation."


11. How do you debug a test failing only in CI?

Topic: CI tracing, artifacts, headless debugging.
Interview Answer:"When a test passes locally (headed/headless) but fails in CI, I use CI artifacts and diagnostic tools:

Playwright Traces (trace: 'on-first-retry' or 'retain-on-failure'): Inspect the exact interactive timeline, network requests, console logs, DOM snapshots, and screenshots leading up to the failure using trace.playwright.dev.
CI Videos & Screenshots: Review failure screenshots and video recordings attached to CI job artifacts.
Environment Parity: Check for timezone, headless viewport size discrepancies (viewport: { width: 1280, height: 720 }), or race conditions caused by slower CI CPU/memory.
Debug Mode: Run CI Docker container locally or use PWDEBUG=1 to step through execution interactively."


12. How do you design reusable Page Objects/components?

Topic: Composition over inheritance, encapsulation, atomic locators.
Interview Answer:"I follow the Composition over Inheritance principle:

Encapsulation: Page classes should only expose business-level methods (e.g., cartPage.addItem(productName)), never exposing raw Playwright locators or test assertions (expect) inside Page Objects.
Component Reuse: Extract repeating UI widgets (like a custom dropdown, date picker, or sidebar menu) into separate Component classes. Pages then compose these components.
Dynamic Locators: Use scoped locators inside components (e.g., this.container = page.locator('.modal'); this.submitBtn = this.container.locator('button[type="submit"]');) to prevent locator collisions across different parts of the app."


13. Explain async/await and Promises.

Topic: JavaScript asynchronous execution, Playwright asynchronous API design.
Interview Answer:"Playwright’s entire API is asynchronous because browser communication happens over network protocols (CDP/WebSockets).

Promise: An object representing the eventual completion (or failure) of an asynchronous operation and its resulting value.
async/await: Syntactic sugar built on top of Promises that allows writing asynchronous code in a synchronous, readable manner.
Framework Context: Every Playwright action (page.click(), locator.fill(), page.goto()) returns a Promise. We must await them to ensure execution pauses until the browser acknowledges action completion. Forgetting an await is a common bug leading to race conditions."


14. Explain interface, type, generics and any in TypeScript.

Topic: TypeScript fundamentals in test automation frameworks.
Interview Answer:interface: Defines the shape of an object. Ideal for defining Page Object properties, test configuration schemas, and extending object contracts. Supports declaration merging.
type: Used for type aliases, union types (type Status = 'pass' | 'fail'), and primitive/tuple combinations.
Generics (<T>): Allows writing reusable, type-safe functions or classes (e.g., a generic API client wrapper async get<T>(endpoint: string): Promise<T>).
any: Opts out of type checking. Best Practice: Avoid any entirely in enterprise frameworks. Use unknown or strict typing/generics to maintain robust type safety across test data and API payloads."


15. Design a scalable Playwright framework from scratch.

Topic: End-to-end framework design synthesis.
Interview Answer:"To design a scalable enterprise Playwright + TypeScript framework from scratch, I would structure it as follows:

Directory Structure:

```

├── .github/workflows/ci.yml       # CI/CD pipeline (GitHub Actions)
├── config/                        # Environment configs (qa, stage, prod)
├── src/
│   ├── api/                       # API clients & data seeders
│   ├── components/                # Reusable UI components / widgets
│   ├── fixtures/                  # Custom test fixtures (auth, db, pages)
│   ├── pages/                     # Page Object Models
│   ├── types/                     # TS interfaces & types
│   └── utils/                     # Helpers, loggers, data generators
├── tests/                         # Test suites (.spec.ts files)
├── playwright.config.ts           # Central framework configuration
└── package.json
```
Configuration (playwright.config.ts):



Setup multi-project configuration (Chromium, Firefox, WebKit, Mobile Viewports).
Configure base URLs, global timeouts, fullyParallel: true, and automatic HTML/Allure reporting with trace: 'on-first-retry'.State Management & Auth: Implement global setup or fixture-level storageState injection to bypass manual login UI flows.
CI/CD Integration: Integrate GitHub Actions to run tests in parallel across matrix shards, uploading Playwright HTML reports and traces as artifacts on failure."
