# [Epic] UI State & Auth Migration to Core

**Parent:** [Epic] UI Application Refactoring & Implementation
**Project:** UI Migration
**Project Number:** 9
**Labels:** epic, migration, core

## Objective
Migrate all UI state management, form updates, and login mechanisms (Keycloak) to the `@digital-assistant/core` package. The core package already contains the Redux store setup and key slices (user, editing, validation). The goal is to switch the client application to consume these core resources, migrate any remaining authentication logic, and remove redundant local code.

## Scope
- **Authentication**: Move Keycloak integration, session management, and auth services to `core`.
- **State Management**: Switch client to use the existing Redux store in `core`. Verify and migrate any missing slices.
- **Form Handling**: Migrate form state logic, validation, and submission handlers to `core` (e.g., via custom hooks).
- **Configuration**: Migrate feature flags and custom configuration to `core` to centralize feature toggling.
- **Notifications**: Migrate notification logic to `core` to allow SDK-triggered notifications independent of the client UI framework.

## Success Criteria
- All auth logic resides in `core`.
- Client application uses the Redux store from `@digital-assistant/core`.
- Local `src/redux` directory is removed.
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

Scenario: Token validation on API requests
  Given the user is authenticated
  When the application makes an API request
  Then the AuthManager should validate the token expiration
  And if expired, it should attempt to refresh the token before the request

Scenario: User logout clears session securely
  Given the user is logged in
  When the user clicks logout
  Then the AuthManager should clear the session from local storage
  And redirect the user to the Keycloak logout endpoint
  And the user should be redirected back to the public landing page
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
- [ ] Implement `validateToken` and `handleLogout`.
  ```gherkin
  Scenario: Security checks
    Given AuthManager
    When validateToken is called
    Then it should return false if token is expired
    
  Scenario: Logout handling
    Given AuthManager
    When logout is called
    Then it should clear all storage and redirect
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
As a developer, I want to switch the client application to use the existing Redux store in the core package to eliminate code duplication and ensure consistency.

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
- Verify core slices.
- Connect client to core store.
- Remove local Redux files.

#### [Task] Verify and Consolidate Core Store
**Parent:** [Story] Migrate State Management to Core
**Labels:** task, dev

**Description**
Verify that `packages/core/src/store` contains all necessary slices (`user`, `editing`, `validation`, etc.) and matches the functionality of the local `src/redux`.

**Subtasks**
- [ ] Compare `src/redux/editingStep.ts` with `packages/core/src/store/slices/editingSlice.ts`.
  ```gherkin
  Scenario: Editing Slice Verification
    Given both editing slice files
    When compared
    Then they should be functionally equivalent
  ```
- [ ] Compare `src/redux/validation.ts` with `packages/core/src/store/slices/validationSlice.ts`.
  ```gherkin
  Scenario: Validation Slice Verification
    Given both validation slice files
    When compared
    Then they should be functionally equivalent
  ```
- [ ] Ensure `userSlice` in core covers all user state requirements.
  ```gherkin
  Scenario: User Slice Verification
    Given the core userSlice
    When checked against client requirements
    Then it should support all auth and session data needs
  ```

#### [Task] Update Client to use Core Store
**Parent:** [Story] Migrate State Management to Core
**Labels:** task, dev

**Description**
Update `src/index.tsx` (or `App.tsx`) to provide the store from `core` and update all selectors/dispatchers.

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
- [ ] Update components to use hooks (`useAppDispatch`, `useAppSelector`) from `@digital-assistant/core`.
  ```gherkin
  Scenario: Component updates
    Given components using useSelector
    When updated to core hooks
    Then they should receive state updates
  ```

#### [Task] Remove Local Redux Files
**Parent:** [Story] Migrate State Management to Core
**Labels:** task, dev

**Description**
Remove the redundant `src/redux` directory after confirming the client is successfully using the core store.

**Subtasks**
- [ ] Delete `src/redux` directory.
  ```gherkin
  Scenario: Cleanup
    Given the client application is using core store
    When src/redux is deleted
    Then the application should still build and run
  ```
- [ ] Verify no local imports remain.
  ```gherkin
  Scenario: Import Verification
    Given the codebase
    When searched for src/redux imports
    Then zero results should be found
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

---

## [Story] Migrate Feature Flags to Core
**Parent:** [Epic] UI State & Auth Migration to Core
**Labels:** story, config, core

### User Story
As a developer, I want to centralize feature flags and configuration in the core package so that UI features (like profanity checks, element name editing) can be toggled consistently across different implementations.

### Acceptance Criteria

```gherkin
Scenario: Feature flags control UI rendering
  Given the application is configured with specific flags from core
  When the application renders
  Then UI sections (e.g., profanity check, edit name) should be visible or hidden based on the core configuration
```

### Technical Tasks
- Move `CustomConfig` to core.
- Update client to use core config.

#### [Task] Move CustomConfig to Core
**Parent:** [Story] Migrate Feature Flags to Core
**Labels:** task, dev

**Description**
Move `src/config/CustomConfig.ts` to `packages/core/src/config/CustomConfig.ts` and export it.

**Subtasks**
- [ ] Create `packages/core/src/config` directory.
  ```gherkin
  Scenario: Directory creation
    Given the core package
    When config directory is created
    Then it should be ready for files
  ```
- [ ] Move `CustomConfig.ts` to core and ensure types are exported.
  ```gherkin
  Scenario: File move
    Given CustomConfig.ts
    When moved to core
    Then it should export CustomConfig and CustomConfigPropTypes
  ```
- [ ] Export from `packages/core/index.ts`.
  ```gherkin
  Scenario: Public API
    Given core index
    When config is exported
    Then consumers can import it
  ```

#### [Task] Update Client to use Core Config
**Parent:** [Story] Migrate Feature Flags to Core
**Labels:** task, dev

**Description**
Update `App.tsx` and other files to import `CustomConfig` from `@digital-assistant/core`.

**Subtasks**
- [ ] Update imports in `App.tsx`.
  ```gherkin
  Scenario: Import update
    Given App.tsx
    When imports are changed to @digital-assistant/core
    Then the application should compile
  ```
- [ ] Verify global assignment `window.UDAGlobalConfig`.
  ```gherkin
  Scenario: Global config
    Given the application start
    When initialized
    Then window.UDAGlobalConfig should be populated from core config
  ```
- [ ] Remove local `src/config/CustomConfig.ts`.
  ```gherkin
  Scenario: Cleanup
    Given client using core config
    When local file is deleted
    Then build should succeed
  ```

---

## [Story] Migrate Notification System to Core
**Parent:** [Epic] UI State & Auth Migration to Core
**Labels:** story, notification, core

### User Story
As a developer, I want the notification system to be part of the core SDK so that notifications can be triggered independently of the client's UI framework (e.g., Ant Design) and state.

### Acceptance Criteria

```gherkin
Scenario: SDK triggers notification without UI dependency
  Given the SDK is initialized
  When the SDK calls addNotification
  Then a notification should appear on the screen (e.g., via SweetAlert2)
  And it should not rely on the React component tree or Ant Design context

Scenario: Notification styling in Shadow DOM
  Given the application is running in a Shadow DOM environment
  When a notification is triggered
  Then it should be correctly styled and appended within the Shadow DOM container
```

### Technical Tasks
- Verify core notification logic.
- Switch client to core notifications.

#### [Task] Verify Core Notification Utility
**Parent:** [Story] Migrate Notification System to Core
**Labels:** task, dev

**Description**
Ensure `packages/core/src/util/notification/addNotification.ts` is robust and handles Shadow DOM injection correctly.

**Subtasks**
- [ ] Verify `sweetalert2` integration.
  ```gherkin
  Scenario: Library check
    Given package.json
    When checked
    Then sweetalert2 should be a dependency
  ```
- [ ] Test Shadow DOM injection logic.
  ```gherkin
  Scenario: Shadow DOM support
    Given a Shadow DOM root
    When addNotification is called
    Then the alert container should be appended to the shadow root
  ```

#### [Task] Update Client to use Core Notifications
**Parent:** [Story] Migrate Notification System to Core
**Labels:** task, dev

**Description**
Replace usage of `src/util/addNotification.ts` (Ant Design) with `@digital-assistant/core`'s `addNotification`.

**Subtasks**
- [ ] Update imports in all files.
  ```gherkin
  Scenario: Refactoring
    Given files using local addNotification
    When updated to import from @digital-assistant/core
    Then functionality should remain consistent
  ```
- [ ] Remove `src/util/addNotification.ts`.
  ```gherkin
  Scenario: Cleanup
    Given migration complete
    When local file is deleted
    Then build should pass
  ```


