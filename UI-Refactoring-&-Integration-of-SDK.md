# [Epic] UI State & Auth Migration to Core

**Parent:** [Epic] UI Application Refactoring & Implementation
**Project:** UI Migration
**Project Number:** 9
**Labels:** epic, migration, core

## Objective
Migrate all UI state management, form updates, and login mechanisms (Keycloak) to the `@digital-assistant/core` package. This aims to centralize logic, improve reusability across different platforms (web, extension), and enforce a clean separation of concerns.

## Scope
- **Authentication**: Move Keycloak integration, session management, and auth services to `core`.
- **State Management**: Move Redux store configuration, slices, and selectors to `core`.
- **Form Handling**: Migrate form state logic, validation, and submission handlers to `core` (e.g., via custom hooks).

## Success Criteria
- All auth logic resides in `core`.
- Redux store is initialized and managed in `core`.
- Client application consumes state and auth from `core`.
- No regression in login flow or form functionality.
- Security best practices (token handling) are maintained or improved.

---

## [Story] Migrate Authentication to Core
**Parent:** [Epic] UI State & Auth Migration to Core
**Labels:** story, auth, core

### User Story
As a developer, I want the authentication logic to be centralized in the core package so that it can be reused across different client implementations.

### Acceptance Criteria

```gherkin
Scenario: User logs in successfully via Core AuthManager
  Given the application is initialized with the Core AuthManager
  When the user initiates the login process
  Then the AuthManager should redirect to the Keycloak login page
  And upon successful authentication, a valid session token should be stored securely

Scenario: Session persistence across reloads
  Given the user is logged in and has a valid session
  When the user refreshes the page
  Then the AuthManager should retrieve the existing session
  And the user should remain authenticated without re-login
```

### Technical Tasks
- Move `AuthService` to core.
- Implement `AuthManager` interface.
- Secure token storage.

#### [Task] Move KeycloakStore and Auth Utilities to Core
**Parent:** [Story] Migrate Authentication to Core
**Labels:** task, dev

**Description**
Move `src/util/KeycloakStore.ts`, `src/util/UDAGetSessionKey.ts`, `src/util/UDABindAuthenticatedAccount.ts`, and related auth utilities to `packages/core/src/auth`.

**Subtasks**
- [ ] Create `packages/core/src/auth` directory.
  ```gherkin
  Scenario: Directory creation
    Given the core package structure
    When the directory is created
    Then it should be recognized as a valid module path
  ```
- [ ] Move files and update imports.
  ```gherkin
  Scenario: File relocation
    Given the auth utility files
    When moved to the new directory
    Then they should compile without errors
  ```
- [ ] Ensure dependencies (keycloak-js) are added to `packages/core/package.json`.
  ```gherkin
  Scenario: Dependency management
    Given package.json
    When keycloak-js is added
    Then it should be available for import in core files
  ```
- [ ] Export necessary functions from `packages/core/index.ts`.
  ```gherkin
  Scenario: Public API
    Given the core index file
    When auth functions are exported
    Then consumers should be able to import them directly
  ```

#### [Task] Implement AuthManager in Core
**Parent:** [Story] Migrate Authentication to Core
**Labels:** task, dev

**Description**
Refactor `AuthService.ts` into a class or module in `core` that manages the auth lifecycle.

**Subtasks**
- [ ] Create `AuthManager` class in `core`.
  ```gherkin
  Scenario: Class definition
    Given the core auth module
    When AuthManager is defined
    Then it should be instantiable
  ```
- [ ] Implement methods: `login`, `logout`, `checkSession`, `refreshToken`.
  ```gherkin
  Scenario: Method implementation
    Given AuthManager instance
    When login is called
    Then it should initiate auth flow
  ```
- [ ] Handle Keycloak events within `AuthManager`.
  ```gherkin
  Scenario: Event handling
    Given Keycloak instance
    When onAuthSuccess triggers
    Then AuthManager should update internal state
  ```
- [ ] Add unit tests for `AuthManager`.
  ```gherkin
  Scenario: Testing
    Given AuthManager tests
    When run via Jest
    Then all tests should pass
  ```

#### [Task] Update Client to use Core AuthManager
**Parent:** [Story] Migrate Authentication to Core
**Labels:** task, dev

**Description**
Update the frontend client to use the new `AuthManager` from `core` instead of local `AuthService`.

**Subtasks**
- [ ] Remove local `AuthService.ts`.
  ```gherkin
  Scenario: Cleanup
    Given the client codebase
    When AuthService.ts is deleted
    Then the build should fail until replacements are made
  ```
- [ ] Update `App.tsx` and other consumers to import `AuthManager` from `@digital-assistant/core`.
  ```gherkin
  Scenario: Integration
    Given App.tsx
    When updated to use AuthManager
    Then it should compile and run successfully
  ```
- [ ] Verify application startup and auth flow.
  ```gherkin
  Scenario: Verification
    Given the running application
    When accessed in browser
    Then login flow should function identically to before
  ```

---

## [Story] Migrate State Management to Core
**Parent:** [Epic] UI State & Auth Migration to Core
**Labels:** story, state, core

### User Story
As a developer, I want the global state management (Redux) to be defined in the core package to ensure consistent state structure and logic.

### Acceptance Criteria

```gherkin
Scenario: Application initializes with Core Redux Store
  Given the application is starting up
  When the root component renders
  Then the Redux store should be initialized from the core package
  And the initial state should match the defined core state structure

Scenario: Updating step details updates the global state
  Given the user is editing a step
  When the user modifies the step description
  Then the 'editingStep' slice in the core store should update with the new value
  And the UI should reflect the updated description
```

### Technical Tasks
- Move Redux setup to core.
- Move slices to core.
- Connect client to core store.

#### [Task] Move Redux Setup to Core
**Parent:** [Story] Migrate State Management to Core
**Labels:** task, dev

**Description**
Move `src/redux/index.ts` and store configuration to `packages/core/src/state`.

**Subtasks**
- [ ] Install `@reduxjs/toolkit` and `react-redux` in `packages/core`.
  ```gherkin
  Scenario: Dependencies
    Given package.json
    When redux packages are installed
    Then they should be listed in dependencies
  ```
- [ ] Create `packages/core/src/state/store.ts`.
  ```gherkin
  Scenario: Store file
    Given the state directory
    When store.ts is created
    Then it should export configureStore
  ```
- [ ] Define `RootState` and `AppDispatch` in `core`.
  ```gherkin
  Scenario: Typing
    Given the store configuration
    When types are defined
    Then they should correctly infer state structure
  ```
- [ ] Export `store`, `useAppDispatch`, `useAppSelector` from `core`.
  ```gherkin
  Scenario: Exports
    Given the store setup
    When hooks are exported
    Then they should be typed and usable by consumers
  ```

#### [Task] Move EditingStep Slice to Core
**Parent:** [Story] Migrate State Management to Core
**Labels:** task, dev

**Description**
Move `src/redux/editingStep.ts` and other slices to `packages/core/src/state/slices`.

**Subtasks**
- [ ] Move slice files.
  ```gherkin
  Scenario: File move
    Given existing slices
    When moved to core
    Then file structure should be correct
  ```
- [ ] Update imports in slices.
  ```gherkin
  Scenario: Import fix
    Given moved slices
    When imports are updated
    Then no relative path errors should exist
  ```
- [ ] Register slices in the `core` store configuration.
  ```gherkin
  Scenario: Registration
    Given store.ts
    When slices are added to reducer object
    Then state should include slice keys
  ```
- [ ] Add unit tests for reducers in `core`.
  ```gherkin
  Scenario: Testing
    Given reducer tests
    When executed
    Then logic should be verified
  ```

#### [Task] Update Client to use Core Store
**Parent:** [Story] Migrate State Management to Core
**Labels:** task, dev

**Description**
Update `src/index.tsx` (or `App.tsx`) to provide the store from `core`.

**Subtasks**
- [ ] Import `store` from `@digital-assistant/core`.
  ```gherkin
  Scenario: Import
    Given client entry point
    When store is imported
    Then it should resolve successfully
  ```
- [ ] Wrap app with `<Provider store={store}>`.
  ```gherkin
  Scenario: Provider
    Given React tree
    When wrapped with Provider
    Then context should be available
  ```
- [ ] Update components to use hooks from `@digital-assistant/core` (or re-export them).
  ```gherkin
  Scenario: Component updates
    Given components using useSelector
    When updated to core hooks
    Then they should receive state updates
  ```

---

## [Story] Migrate Form Logic to Core
**Parent:** [Epic] UI State & Auth Migration to Core
**Labels:** story, forms, core

### User Story
As a developer, I want form validation and state logic to be reusable and testable within the core package.

### Acceptance Criteria

```gherkin
Scenario: Validating step name input
  Given the user is on the step edit form
  When the user enters a step name containing profanity
  Then the core validation logic should detect the profanity
  And the form should display an error message returned by the hook

Scenario: Saving a valid step
  Given the user has entered valid step details
  When the user clicks the save button
  Then the useStepForm hook should trigger the save action
  And the record should be updated in the core store
```

### Technical Tasks
- Extract logic to `useStepForm` hook.
- Move validation to core.
- Refactor `EditableStepForm`.

#### [Task] Extract Form Logic to Core Hook
**Parent:** [Story] Migrate Form Logic to Core
**Labels:** task, dev

**Description**
Create `useStepForm` hook in `packages/core/src/hooks` that encapsulates the logic currently in `EditableStepForm.tsx`.

**Subtasks**
- [ ] Identify state variables (`stepEditValue`, `tooltip`, etc.).
  ```gherkin
  Scenario: Analysis
    Given existing component
    When state is analyzed
    Then all necessary state should be listed
  ```
- [ ] Identify handlers (`validateStepName`, `saveStep`, `checkProfanity`).
  ```gherkin
  Scenario: Analysis
    Given existing methods
    When handlers are identified
    Then logic should be mapped to hook functions
  ```
- [ ] Create `useStepForm` hook returning state and handlers.
  ```gherkin
  Scenario: Hook creation
    Given new hook file
    When implemented
    Then it should return all needed props
  ```
- [ ] Move `profanityCheck` and other service calls to be managed by the hook.
  ```gherkin
  Scenario: Service integration
    Given the hook
    When it calls services
    Then side effects should be handled correctly
  ```

#### [Task] Refactor EditableStepForm to use Core Hook
**Parent:** [Story] Migrate Form Logic to Core
**Labels:** task, dev

**Description**
Update `EditableStepForm.tsx` to use the new `useStepForm` hook.

**Subtasks**
- [ ] Import `useStepForm` from `@digital-assistant/core`.
  ```gherkin
  Scenario: Import
    Given component file
    When hook is imported
    Then it should be available
  ```
- [ ] Replace local state and handlers with hook values.
  ```gherkin
  Scenario: Replacement
    Given component JSX
    When props are replaced with hook returns
    Then no local state should remain
  ```
- [ ] Ensure UI behaves exactly as before.
  ```gherkin
  Scenario: Regression test
    Given refactored component
    When user interacts
    Then behavior should match original implementation
  ```
