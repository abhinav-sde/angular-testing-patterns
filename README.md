# Angular Testing Masterclass

Welcome to the Angular Testing repository. This guide covers unit, component, integration, and E2E testing, with a sample Angular app and interview questions.

## Table of Contents

### 1. Testing Pyramid
- 1.1 [What levels of testing does Angular use?](#11-what-levels-of-testing-does-angular-use)
- 1.2 [Unit vs component vs E2E](#12-unit-vs-component-vs-e2e)

### 2. Tools
- 2.1 [Jasmine, Karma, and TestBed](#21-jasmine-karma-and-testbed)
- 2.2 [Why Jest?](#22-why-jest)
- 2.3 [Cypress vs Playwright](#23-cypress-vs-playwright)

### 3. Practical Patterns
- 3.1 [How do you test a service?](#31-how-do-you-test-a-service)
- 3.2 [Shallow vs deep component tests](#32-shallow-vs-deep-component-tests)
- 3.3 [How do you mock HttpClient?](#33-how-do-you-mock-httpclient)
- 3.4 [What is a component harness?](#34-what-is-a-component-harness)
- 3.5 [What is the Page Object Model?](#35-what-is-the-page-object-model)

### 4. Study Tracks in This Repo
- 4.1 [Topic index](#41-topic-index)

---

## 1. Testing Pyramid

### 1.1 What levels of testing does Angular use?
- Many fast unit tests, fewer component/integration tests, and a small E2E suite for critical flows.

### 1.2 Unit vs component vs E2E
- **Unit**: pipes, pure functions, service logic.
- **Component**: template + class together through TestBed.
- **E2E**: real browser, routing, and backend or mocked network.

[Back to Top](#table-of-contents)

---

## 2. Tools

### 2.1 Jasmine, Karma, and TestBed
- Jasmine provides `describe`, `it`, and `expect`.
- Karma runs tests in a browser.
- TestBed configures Angular DI for the test.

### 2.2 Why Jest?
- Faster startup, parallel runs, snapshots, and simpler CI.
- Common replacement for Karma + Jasmine in modern Angular apps.

### 2.3 Cypress vs Playwright
- Both drive a real browser for E2E flows.
- Prefer them over Protractor. Use stable selectors and page objects.

[Back to Top](#table-of-contents)

---

## 3. Practical Patterns

### 3.1 How do you test a service?
- Provide the service in TestBed, mock HTTP or collaborators, and assert returned values or side effects.
- For observables, assert emissions with marble tests or subscribe helpers.

### 3.2 Shallow vs deep component tests
- Shallow: stub child components and test the target in isolation.
- Deep: render children when the interaction between them is the behavior under test.

### 3.3 How do you mock HttpClient?
- Use `HttpClientTestingModule` / `provideHttpClientTesting`.
- Expect a request, flush a response, and verify the service mapping.

### 3.4 What is a component harness?
- A test API over a component that hides DOM structure.
- Tests stay stable when markup changes. Angular Material ships harnesses; you can write your own.

### 3.5 What is the Page Object Model?
- E2E tests talk to page objects, not raw selectors scattered through specs.
- Selectors live in one place, so UI changes are cheaper to update.

[Back to Top](#table-of-contents)

---

## 4. Study Tracks in This Repo

### 4.1 Topic index
- [AngularTestingApp](./AngularTestingApp/README.md)
- [Interview Questions](./Interview-Questions.md)

[Back to Top](#table-of-contents)

---

Personal Project by Abhinav Jha
