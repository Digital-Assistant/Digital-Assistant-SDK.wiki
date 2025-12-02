# [Parent Epic] UI Application Refactoring & Implementation

**Project:** UI Migration
**Labels:** epic, master, architecture, refactoring
**Status:** In Progress
**Child Epics:** Epic 9, Epic 10, Epic 11

## Objective
To modularize and modernize the legacy client application by strictly decoupling **Business Logic**, **State Management**, and **Infrastructure** from the **UI Presentation Layer**.

The goal is to transform the Client Application into a "Thin Client" (View Layer) that relies exclusively on the `@digital-assistant/core` shared library for all functionality.

## High-Level System Architecture

```mermaid
graph TB
    subgraph "Presentation Layer (Thin Client)"
        UI[Client Application]
        Views[React Components]
        Layouts[Page Layouts]
        UI --- Views --- Layouts
    end

    subgraph "The Bridge (@digital-assistant/core)"
        direction TB
        Hooks[Custom Hooks Interface]
        AuthMgr[Auth Manager]
        Store[Global Redux Store]
        Services[Shared Services]
        
        Hooks --> Store
        Hooks --> Services
    end

    subgraph "Infrastructure & External"
        API[Backend APIs]
        IDP[Keycloak Identity Provider]
        Browser[Browser APIs Speech/Storage]
    end

    %% Relationships
    UI -->|Consumes| Hooks
    UI -->|Consumes| AuthMgr
    
    AuthMgr -->|Authenticates| IDP
    Services -->|Wraps| Browser
    Store -->|Syncs| API
```

## Master Acceptance Criteria
```gherkin
Feature: Full Architecture Refactoring
  As a System Architect
  I want a strict separation between UI and Logic
  So that the system is scalable and maintainable

  Scenario: Codebase Cleanup
    Given the migration is marked complete
    When I inspect the Client Application source code
    Then I should see NO local Redux setup
    And I should see NO direct Keycloak dependencies
    And I should see NO raw API calls inside UI components

  Scenario: Functional Parity
    Given the refactored application
    When a user performs a critical workflow (Login -> Edit Step -> Save -> Logout)
    Then the behavior should be identical to the legacy application
```

---
---

# [Epic 1] Core Infrastructure & Authentication Refactoring

**Parent:** [Epic] UI Application Refactoring & Implementation
**Project:** UI Migration
**Project Number:** 9
**Labels:** epic, migration, core, auth, infrastructure

## Objective
Establish the foundational configuration and security layer within the `@digital-assistant/core` package.

## Epic Acceptance Criteria
```gherkin
Feature: Core Infrastructure Setup
  Scenario: Application Bootstrap
    Given the application is starting
    When it initializes
    Then it should load configuration from Core
    And the AuthManager should determine the session state
```

## [Story] Centralize Application Configuration
**Labels:** story, config, core

### User Story
As a developer, I want to centralize feature flags and configuration in the core package so that UI features can be toggled consistently.

### Architecture
```mermaid
graph TD
    Core[Core Package] -->|Exports Defaults| Config[CustomConfig]
    Client[Client App] -->|Imports| Config
    Client -->|Initializes| Global[window.UDAGlobalConfig]
    Global -->|Read By| Legacy[Legacy Components]
    Config -->|Read By| Modern[Modern Components]
```

### Acceptance Criteria
```gherkin
Scenario: Feature flags control UI rendering
  Given the application is configured with specific flags from core
  When the application renders
  Then UI sections (e.g., profanity check) should be visible or hidden based on the core configuration
```

### Technical Tasks

#### [Task] Port CustomConfig and Feature Flags to Core
**Description:** Move `src/config/CustomConfig.ts` to `packages/core/src/config/CustomConfig.ts` and ensure types are exported.
**Agent Verification Steps:**
1.  **File Existence:** `packages/core/src/config/CustomConfig.ts` must exist.
2.  **Type Export:** The file must export `interface CustomConfig`.
3.  **Value Export:** The file must export a default configuration object.
4.  **Index Export:** `packages/core/index.ts` must export `CustomConfig` and `CustomConfigPropTypes`.

#### [Task] Refactor Client to Consume Core Configuration
**Description:** Update `App.tsx` and other files to import `CustomConfig` from `@digital-assistant/core`.
**Agent Verification Steps:**
1.  **Import Update:** `src/App.tsx` must import config from `@digital-assistant/core`.
2.  **Global Assignment:** Confirm `window.UDAGlobalConfig` is assigned values from the imported core config.
3.  **Legacy Cleanup:** Verify `src/config/CustomConfig.ts` has been deleted.
4.  **Build Check:** Run `npm run build` on the client to ensure no missing module errors.

---

## [Story] Abstract Authentication Logic into Core Manager
**Labels:** story, auth, core, security

### User Story
As a developer, I want the authentication logic to be centralized in the core package so that it can be reused across different client implementations.

### Architecture
```mermaid
graph TD
    Client[Client App] -->|Uses| AuthManager[Core AuthManager]
    AuthManager -->|Manages| Keycloak[Keycloak Instance]
    AuthManager -->|Stores| Storage[Secure Storage]
    Keycloak -->|Authenticates| IDP[Identity Provider]
```

### Acceptance Criteria
```gherkin
Scenario: User logs in successfully via Core AuthManager
  Given the application is initialized with the Core AuthManager
  When the user initiates the login process
  Then the AuthManager should redirect to the Keycloak login page
  And upon successful authentication, a valid session token should be stored securely
```

### Technical Tasks

#### [Task] Port Keycloak Adapters and Auth Utilities to Core
**Description:** Move `src/util/KeycloakStore.ts` and related auth utilities to `packages/core/src/auth`.
**Agent Verification Steps:**
1.  **File Location:** `packages/core/src/auth/KeycloakStore.ts` exists.
2.  **Dependencies:** `packages/core/package.json` includes `keycloak-js` in dependencies.
3.  **Imports:** The file does not import from `../../src` (no relative imports back to client).
4.  **Compilation:** Run `tsc` in `packages/core` to ensure the file compiles without errors.

#### [Task] Implement AuthManager Service Class in Core
**Description:** Refactor `AuthService.ts` into a class in `core` that manages the auth lifecycle.
**Agent Verification Steps:**
1.  **Class Definition:** `AuthManager` class is defined in `packages/core/src/auth/AuthManager.ts`.
2.  **Method Signatures:** Class contains public methods: `login()`, `logout()`, `getToken()`, `isAuthenticated()`.
3.  **Event Handling:** Code contains logic to handle Keycloak `onTokenExpired` events.
4.  **Storage:** Code uses `sessionStorage` or `localStorage` to persist state, not global variables.

#### [Task] Integrate Client App with Core AuthManager
**Description:** Update the frontend client to use the new `AuthManager` from `core` and remove local `AuthService`.
**Agent Verification Steps:**
1.  **Cleanup:** `src/services/AuthService.ts` (or equivalent) is deleted.
2.  **Initialization:** `src/App.tsx` initializes `AuthManager` on mount.
3.  **Usage:** Search codebase for `AuthService.login`; strictly 0 results found.
4.  **Replacement:** Search codebase for `AuthManager.login`; results found in Login component.

---
---

# [Epic 2] State Management & Business Logic Migration

**Parent:** [Epic] UI Application Refactoring & Implementation
**Project:** UI Migration
**Project Number:** 10
**Labels:** epic, migration, core, state, forms

## Objective
Migrate the "brain" of the application. This involves switching the Global Redux store to the Core implementation and extracting complex form logic into reusable React Hooks.

## Epic Acceptance Criteria
```gherkin
Feature: State and Logic Migration
  Scenario: State Updates
    Given the user performs an action
    When the action is dispatched
    Then the Core Store should update
    And the UI should reflect the change
```

## [Story] Unify Global State Management
**Labels:** story, state, redux, core

### User Story
As a developer, I want to switch the client application to use the existing Redux store in the core package to eliminate code duplication.

### Architecture
```mermaid
graph TD
    Client[Client Components] -->|Dispatch Action| Store[Core Redux Store]
    Store -->|Reducers| RootReducer[Root Reducer]
    RootReducer -->|Updates| UserSlice[User Slice]
    RootReducer -->|Updates| EditSlice[Editing Slice]
    Store -->|Select State| Client
```

### Acceptance Criteria
```gherkin
Scenario: Application initializes with Core Redux Store
  Given the application is starting up
  When the root component renders
  Then the Redux store should be initialized from the core package
```

### Technical Tasks

#### [Task] Audit and Synchronize Core Redux Slices
**Description:** Verify that `packages/core/src/store` contains all necessary slices and matches local functionality.
**Agent Verification Steps:**
1.  **File Check:** `packages/core/src/store/slices/editingSlice.ts` exists.
2.  **File Check:** `packages/core/src/store/slices/validationSlice.ts` exists.
3.  **Action Check:** Verify `editingSlice` exports actions for `setStepName` and `setStepDescription`.
4.  **Type Check:** Ensure slice State interfaces match the Client's `src/types` requirements.

#### [Task] Inject Core Store into Client Application
**Description:** Update `src/index.tsx` to provide the store from `core`.
**Agent Verification Steps:**
1.  **Provider Import:** `src/index.tsx` imports `store` from `@digital-assistant/core`.
2.  **Hook Usage:** `src/hooks/redux.ts` (if exists) re-exports `useAppDispatch` and `useAppSelector` from `@digital-assistant/core`.
3.  **No Local Store:** `src/index.tsx` does NOT import `createStore` or `configureStore` locally.

#### [Task] Decommission Legacy Redux Directory
**Description:** Remove the redundant `src/redux` directory.
**Agent Verification Steps:**
1.  **Deletion:** Directory `src/redux` does not exist.
2.  **Import Scan:** specific regex search `from ['"]\.\.?\/redux` returns 0 matches in `src/`.
3.  **Build:** `npm start` launches the application without "Module not found" errors.

---

## [Story] Extract Step Editing Logic to Core Hooks
**Labels:** story, forms, core, hooks

### User Story
As a developer, I want form validation and state logic to be reusable and testable within the core package via custom hooks.

### Architecture
```mermaid
graph TD
    Form[EditableStepForm] -->|Uses| Hook[useStepForm Hook]
    Hook -->|Validates| Validation[Core Validation Logic]
    Hook -->|Updates| Store[Core Redux Store]
```

### Acceptance Criteria
```gherkin
Scenario: Validating step name input
  Given the user is on the step edit form
  When the user enters a step name containing profanity
  Then the core validation logic should detect the profanity via the hook
```

### Technical Tasks

#### [Task] Implement useStepForm Hook with Validation
**Description:** Create `useStepForm` hook in `packages/core/src/hooks` encapsulating logic from `EditableStepForm.tsx`.
**Agent Verification Steps:**
1.  **File Creation:** `packages/core/src/hooks/useStepForm.ts` exists.
2.  **Signature:** Hook accepts `initialData` and returns `{ values, errors, handleChange, handleSubmit }`.
3.  **Logic Port:** The `profanityCheck` logic is present inside the `handleSubmit` or validation function within the hook.
4.  **Dependency:** Hook imports actions from `../store/slices/editingSlice`.

#### [Task] Refactor EditableStepForm to Consume Hook
**Description:** Update `EditableStepForm.tsx` to use the new `useStepForm` hook.
**Agent Verification Steps:**
1.  **Import:** `EditableStepForm.tsx` imports `useStepForm` from `@digital-assistant/core`.
2.  **State Removal:** Component does NOT contain `useState` for form fields (delegated to hook).
3.  **Logic Removal:** Component does NOT contain `checkProfanity` function definition (delegated to hook).
4.  **Render Check:** Component uses variables returned from the hook (e.g., `form.values.name`) in the JSX.

---
---

# [Epic 3] Shared UI Services & Utilities Migration

**Parent:** [Epic] UI Application Refactoring & Implementation
**Project:** UI Migration
**Project Number:** 11
**Labels:** epic, migration, core, ui-services

## Objective
Migrate isolated UI services that interact with browser APIs (Speech Recognition) or global UI overlays (Notifications).

## Epic Acceptance Criteria
```gherkin
Feature: Shared UI Services
  Scenario: Notification Independence
    Given a non-React environment
    When the core notification service is invoked
    Then the notification should render correctly without crashing
```

## [Story] Decouple Notification System from UI Framework
**Labels:** story, notification, core

### User Story
As a developer, I want the notification system to be part of the core SDK so that notifications can be triggered independently of the client's UI framework.

### Architecture
```mermaid
graph TD
    Client[Client App] -->|Calls| Util[Core NotificationUtil]
    Util -->|Configures| Lib[SweetAlert2 / Toast Lib]
    Util -->|Checks| Env[Environment Context]
    Env -->|Target: Web| Body[Document Body]
    Env -->|Target: Extension| Shadow[Shadow DOM]
    Lib -->|Injects HTML| Body
    Lib -->|Injects HTML| Shadow
```

### Acceptance Criteria
```gherkin
Scenario: SDK triggers notification without UI dependency
  Given the SDK is initialized
  When the SDK calls addNotification
  Then a notification should appear on the screen
```

### Technical Tasks

#### [Task] Harden Core Notification Utility for Shadow DOM
**Description:** Ensure `packages/core/src/util/notification/addNotification.ts` is robust and handles Shadow DOM injection.
**Agent Verification Steps:**
1.  **Library Check:** `sweetalert2` is listed in `packages/core/package.json`.
2.  **Shadow Logic:** The function checks for a `shadowRoot` target container passed as an optional argument.
3.  **Fallback:** If no Shadow DOM target is provided, it defaults to `document.body`.
4.  **Styling:** Verify that styles are injected into the shadow root if present.

#### [Task] Replace Client Notification Calls with Core SDK
**Description:** Replace usage of `src/util/addNotification.ts` with `@digital-assistant/core`'s `addNotification`.
**Agent Verification Steps:**
1.  **Global Replace:** Perform find/replace of local import path with `@digital-assistant/core`.
2.  **Deletion:** `src/util/addNotification.ts` is deleted.
3.  **Verification:** Trigger an error in the UI (e.g., failed login) and verify the alert still appears.

---

## [Story] Abstract Speech Recognition Service to Core
**Labels:** story, speech, core

### User Story
As a developer, I want the speech-to-text logic and language configurations to be managed by the core SDK.

### Architecture
```mermaid
graph TD
    Mic[MicButton Component] -->|Calls| Manager[Core SpeechManager]
    Manager -->|Uses| WebAPI[Web Speech API]
```

### Acceptance Criteria
```gherkin
Scenario: Speech recognition handled by Core
  Given the user selects a language
  And clicks the microphone button
  When speech is detected
  Then the Core SDK should process the audio
```

### Technical Tasks

#### [Task] Centralize BCP Language Configuration
**Description:** Move the language list to `packages/core/src/config/languages.ts`.
**Agent Verification Steps:**
1.  **File Existence:** `packages/core/src/config/languages.ts` exists.
2.  **Export:** The file exports a constant array `BCP_LANGUAGES`.
3.  **Import:** `packages/core/index.ts` exports `BCP_LANGUAGES`.

#### [Task] Implement SpeechManager Service Wrapper
**Description:** Create `SpeechManager` in `packages/core/src/services` to wrap `webkitSpeechRecognition`.
**Agent Verification Steps:**
1.  **Class Definition:** `SpeechManager` class exists in Core.
2.  **Browser Check:** Constructor checks for `window.webkitSpeechRecognition`.
3.  **Callback Pattern:** The class accepts a callback function for `onResult` and `onError`.
4.  **Cleanup:** The `stop()` method correctly calls `recognition.stop()`.

#### [Task] Connect MicButton and LanguageSelect to Core Speech Services
**Description:** Update client components to use core speech services.
**Agent Verification Steps:**
1.  **LanguageSelect:** Component imports `BCP_LANGUAGES` from core and maps them to `<option>` tags.
2.  **MicButton:** Component instantiates `new SpeechManager()` (or uses a singleton).
3.  **Handler:** The `onResult` callback in the component correctly sets the component's local text state.