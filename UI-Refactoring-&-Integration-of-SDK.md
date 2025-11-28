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

### Acceptance Criteria (BDD)

**Scenario: User logs in successfully via Core AuthManager**
- **Given** the application is initialized with the Core AuthManager
- **When** the user initiates the login process
- **Then** the AuthManager should redirect to the Keycloak login page
- **And** upon successful authentication, a valid session token should be stored securely

**Scenario: Session persistence across reloads**
- **Given** the user is logged in and has a valid session
- **When** the user refreshes the page
- **Then** the AuthManager should retrieve the existing session
- **And** the user should remain authenticated without re-login

### Technical Tasks
- Move `AuthService` to core.
- Implement `AuthManager` interface.
- Secure token storage.

#### [Task] Move KeycloakStore and Auth Utilities to Core
**Parent:** [Story] Migrate Authentication to Core
**Labels:** task, dev

**Description**
Move [src/util/KeycloakStore.ts](cci:7://file:///home/yureshwar/Desktop/nistapp/projects/udan/UDAN-Frontend/src/util/KeycloakStore.ts:0:0-0:0), [src/util/UDAGetSessionKey.ts](cci:7://file:///home/yureshwar/Desktop/nistapp/projects/udan/UDAN-Frontend/src/util/UDAGetSessionKey.ts:0:0-0:0), [src/util/UDABindAuthenticatedAccount.ts](cci:7://file:///home/yureshwar/Desktop/nistapp/projects/udan/UDAN-Frontend/src/util/UDABindAuthenticatedAccount.ts:0:0-0:0), and related auth utilities to `packages/core/src/auth`.

**Acceptance Criteria (BDD)**
**Scenario: Utilities are accessible from core**
- **Given** the core package is built
- **When** I import `KeycloakStore` from `@digital-assistant/core/auth`
- **Then** it should be available and functional

**Subtasks**
- [ ] Create `packages/core/src/auth` directory.
- [ ] Move files and update imports.
- [ ] Ensure dependencies (keycloak-js) are added to [packages/core/package.json](cci:7://file:///home/yureshwar/Desktop/nistapp/projects/udan/UDAN-Frontend/packages/core/package.json:0:0-0:0).
- [ ] Export necessary functions from `packages/core/index.ts`.

#### [Task] Implement AuthManager in Core
**Parent:** [Story] Migrate Authentication to Core
**Labels:** task, dev

**Description**
Refactor [AuthService.ts](cci:7://file:///home/yureshwar/Desktop/nistapp/projects/udan/UDAN-Frontend/src/AuthService.ts:0:0-0:0) into a class or module in `core` that manages the auth lifecycle.

**Acceptance Criteria (BDD)**
**Scenario: AuthManager handles login**
- **Given** `AuthManager` is initialized
- **When** `login()` is called
- **Then** it should trigger the Keycloak login flow

**Subtasks**
- [ ] Create `AuthManager` class in `core`.
- [ ] Implement methods: `login`, `logout`, `checkSession`, `refreshToken`.
- [ ] Handle Keycloak events within `AuthManager`.
- [ ] Add unit tests for `AuthManager`.

#### [Task] Update Client to use Core AuthManager
**Parent:** [Story] Migrate Authentication to Core
**Labels:** task, dev

**Description**
Update the frontend client to use the new `AuthManager` from `core` instead of local `AuthService`.

**Acceptance Criteria (BDD)**
**Scenario: Client uses Core Auth**
- **Given** the client application is running
- **When** the user clicks login
- **Then** the `AuthManager` from core should handle the request

**Subtasks**
- [ ] Remove local [AuthService.ts](cci:7://file:///home/yureshwar/Desktop/nistapp/projects/udan/UDAN-Frontend/src/AuthService.ts:0:0-0:0).
- [ ] Update [App.tsx](cci:7://file:///home/yureshwar/Desktop/nistapp/projects/udan/UDAN-Frontend/src/App.tsx:0:0-0:0) and other consumers to import `AuthManager` from `@digital-assistant/core`.
- [ ] Verify application startup and auth flow.

---

## [Story] Migrate State Management to Core
**Parent:** [Epic] UI State & Auth Migration to Core
**Labels:** story, state, core

### User Story
As a developer, I want the global state management (Redux) to be defined in the core package to ensure consistent state structure and logic.

### Acceptance Criteria (BDD)

**Scenario: Application initializes with Core Redux Store**
- **Given** the application is starting up
- **When** the root component renders
- **Then** the Redux store should be initialized from the core package
- **And** the initial state should match the defined core state structure

**Scenario: Updating step details updates the global state**
- **Given** the user is editing a step
- **When** the user modifies the step description
- **Then** the 'editingStep' slice in the core store should update with the new value
- **And** the UI should reflect the updated description

### Technical Tasks
- Move Redux setup to core.
- Move slices to core.
- Connect client to core store.

#### [Task] Move Redux Setup to Core
**Parent:** [Story] Migrate State Management to Core
**Labels:** task, dev

**Description**
Move [src/redux/index.ts](cci:7://file:///home/yureshwar/Desktop/nistapp/projects/udan/UDAN-Frontend/src/redux/index.ts:0:0-0:0) and store configuration to `packages/core/src/state`.

**Acceptance Criteria (BDD)**
**Scenario: Store creation**
- **Given** the core package
- **When** `configureStore` is called
- **Then** a valid Redux store should be returned with correct middleware

**Subtasks**
- [ ] Install `@reduxjs/toolkit` and `react-redux` in `packages/core`.
- [ ] Create `packages/core/src/state/store.ts`.
- [ ] Define `RootState` and `AppDispatch` in `core`.
- [ ] Export `store`, `useAppDispatch`, `useAppSelector` from `core`.

#### [Task] Move EditingStep Slice to Core
**Parent:** [Story] Migrate State Management to Core
**Labels:** task, dev

**Description**
Move `src/redux/editingStep.ts` and other slices to `packages/core/src/state/slices`.

**Acceptance Criteria (BDD)**
**Scenario: Slice reducer**
- **Given** the `editingStep` reducer
- **When** an update action is dispatched
- **Then** the state should reflect the changes

**Subtasks**
- [ ] Move slice files.
- [ ] Update imports in slices.
- [ ] Register slices in the `core` store configuration.
- [ ] Add unit tests for reducers in `core`.

#### [Task] Update Client to use Core Store
**Parent:** [Story] Migrate State Management to Core
**Labels:** task, dev

**Description**
Update `src/index.tsx` (or `App.tsx`) to provide the store from `core`.

**Acceptance Criteria (BDD)**
**Scenario: Provider integration**
- **Given** the App component
- **When** it is wrapped with `Provider` using the core store
- **Then** child components should be able to access state via `useAppSelector`

**Subtasks**
- [ ] Import `store` from `@digital-assistant/core`.
- [ ] Wrap app with `<Provider store={store}>`.
- [ ] Update components to use hooks from `@digital-assistant/core` (or re-export them).

---

## [Story] Migrate Form Logic to Core
**Parent:** [Epic] UI State & Auth Migration to Core
**Labels:** story, forms, core

### User Story
As a developer, I want form validation and state logic to be reusable and testable within the core package.

### Acceptance Criteria (BDD)

**Scenario: Validating step name input**
- **Given** the user is on the step edit form
- **When** the user enters a step name containing profanity
- **Then** the core validation logic should detect the profanity
- **And** the form should display an error message returned by the hook

**Scenario: Saving a valid step**
- **Given** the user has entered valid step details
- **When** the user clicks the save button
- **Then** the `useStepForm` hook should trigger the save action
- **And** the record should be updated in the core store

### Technical Tasks
- Extract logic to `useStepForm` hook.
- Move validation to core.
- Refactor `EditableStepForm`.

#### [Task] Extract Form Logic to Core Hook
**Parent:** [Story] Migrate Form Logic to Core
**Labels:** task, dev

**Description**
Create `useStepForm` hook in `packages/core/src/hooks` that encapsulates the logic currently in `EditableStepForm.tsx`.

**Acceptance Criteria (BDD)**
**Scenario: Hook validation**
- **Given** `useStepForm` hook
- **When** invalid data is provided
- **Then** it should return validation errors

**Subtasks**
- [ ] Identify state variables (`stepEditValue`, `tooltip`, etc.).
- [ ] Identify handlers (`validateStepName`, `saveStep`, `checkProfanity`).
- [ ] Create `useStepForm` hook returning state and handlers.
- [ ] Move `profanityCheck` and other service calls to be managed by the hook.

#### [Task] Refactor EditableStepForm to use Core Hook
**Parent:** [Story] Migrate Form Logic to Core
**Labels:** task, dev

**Description**
Update `EditableStepForm.tsx` to use the new `useStepForm` hook.

**Acceptance Criteria (BDD)**
**Scenario: Component rendering**
- **Given** `EditableStepForm` using the core hook
- **When** rendered
- **Then** it should display values from the hook state

**Subtasks**
- [ ] Import `useStepForm` from `@digital-assistant/core`.
- [ ] Replace local state and handlers with hook values.
- [ ] Ensure UI behaves exactly as before.