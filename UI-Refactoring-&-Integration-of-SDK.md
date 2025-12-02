# [Epic] UI Application Refactoring & Implementation

**Project:** UI Migration
**Labels:** epic, master, architecture, refactoring
**Status:** In Progress
**Child Epics:** Epic 1, Epic 2, Epic 3

## Objective
To modularize and modernize the legacy client application by strictly decoupling **Business Logic**, **State Management**, and **Infrastructure** from the **UI Presentation Layer**.

The goal is to transform the Client Application into a "Thin Client" (View Layer) that relies exclusively on the `@digital-assistant/core` shared library for all functionality. This establishes a reusable foundation for future applications (Web, Chrome Extension, Mobile) to share the exact same logic and security protocols.

## High-Level System Architecture

This diagram illustrates the **Target Architecture**. The Client App is reduced to a presentation layer, while the Core Package acts as the "Brain" and "Nervous System," mediating all interactions with external services (APIs, Identity Providers, Browser features).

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

## Strategic Value
*   **Reusability:** The authentication and form logic can now be dropped into a Chrome Extension or Mobile App without rewriting code.
*   **Consistency:** Global configuration and Feature Flags are managed in one place, ensuring all clients behave identically.
*   **Maintainability:** The Client App becomes purely visual. Bugs in logic are fixed in `core` and propagated everywhere via package updates.
*   **Testability:** Core logic can be unit tested without mounting React components or mocking the DOM.

## Roadmap & Phasing

This Master Epic is delivered in three distinct phases (Child Epics):

### Phase 1: Foundation (Infrastructure)
*   **Link:** [Epic 1] Core Infrastructure & Authentication Refactoring
*   **Focus:** Establishing the "plumbing."
*   **Key Deliverables:**
    *   Centralized Configuration & Feature Flags.
    *   Security & Authentication (Keycloak) moved to Core.
    *   Session Management.

### Phase 2: The Brain Transplant (State & Logic)
*   **Link:** [Epic 2] State Management & Business Logic Migration
*   **Focus:** Moving the data and decision-making logic.
*   **Key Deliverables:**
    *   Global Redux Store connected to Client.
    *   `src/redux` folder deletion.
    *   Complex Form Logic extracted to `useStepForm` hooks.

### Phase 3: Utilities (Services)
*   **Link:** [Epic 3] Shared UI Services & Utilities Migration
*   **Focus:** Abstracting browser interactions.
*   **Key Deliverables:**
    *   Notification System (Shadow DOM compatible).
    *   Speech-to-Text Services.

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
    And the network traffic should show interactions initiated by the Core package
```

## Risks & Mitigation
| Risk | Impact | Mitigation Strategy |
| :--- | :--- | :--- |
| **Regression in Auth Flow** | Users cannot login | Do not merge Phase 1 until automated Cypress tests pass on the new AuthManager. |
| **State Desynchronization** | UI doesn't reflect data | Use Redux DevTools to compare state snapshots between Legacy and Core stores during Phase 2. |
| **Dependency Hell** | Version conflicts | Ensure `peerDependencies` in `@digital-assistant/core` are correctly set for React and Redux. |

# [Epic 1] Core Infrastructure & Authentication Refactoring

**Parent:** [Epic] UI Application Refactoring & Implementation
**Project:** UI Migration
**Project Number:** 9
**Labels:** epic, migration, core, auth, infrastructure

## Objective
Establish the foundational configuration and security layer within the `@digital-assistant/core` package. This ensures the application can boot, configure itself (Feature Flags), and authenticate users securely using the shared library before migrating complex business logic.

## High-Level Architecture
This diagram illustrates how the Client Application bootstraps by strictly depending on Core resources for configuration and authentication before rendering the UI.

```mermaid
graph TD
    subgraph "Client Application"
        Boot[App Bootstrap]
    end
    
    subgraph "@digital-assistant/core"
        Config[Global Configuration]
        Auth[AuthManager]
        Storage[Session Storage]
    end
    
    subgraph "External"
        Keycloak[Keycloak IDP]
    end

    Boot -->|1. Loads Static Config| Config
    Boot -->|2. Initializes| Auth
    Auth -->|3. Checks Token| Storage
    Auth -->|4. Redirects if needed | Keycloak
```

## Scope
- **Configuration**: Migrate feature flags and custom configuration to `core`.
- **Authentication**: Move Keycloak integration, session management, and auth services to `core`.

## Success Criteria
- All auth logic resides in `core`.
- `AuthService` is removed from the client.
- Configuration is loaded exclusively from `core`.
- No regression in login flow.

### Epic Acceptance Criteria
```gherkin
Feature: Core Infrastructure Setup
  As a product owner
  I want the app to boot using Core config and auth
  So that the foundation is secure and reusable

  Scenario: Application Bootstrap
    Given the application is starting
    When it initializes
    Then it should load configuration from Core
    And the AuthManager should determine the session state
```

---

## [Story] Centralize Application Configuration
**Parent:** [Epic 1] Core Infrastructure & Authentication Refactoring
**Labels:** story, config, core

### User Story
As a developer, I want to centralize feature flags and configuration in the core package so that UI features can be toggled consistently across different implementations.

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
- [ ] Create `packages/core/src/config` directory.
- [ ] Move `CustomConfig.ts` to core and ensure types are exported.
- [ ] Export from `packages/core/index.ts`.

#### [Task] Refactor Client to Consume Core Configuration
**Description:** Update `App.tsx` and other files to import `CustomConfig` from `@digital-assistant/core`.
- [ ] Update imports in `App.tsx`.
- [ ] Verify global assignment `window.UDAGlobalConfig` is populated from core.
- [ ] Remove local `src/config/CustomConfig.ts`.

---

## [Story] Abstract Authentication Logic into Core Manager
**Parent:** [Epic 1] Core Infrastructure & Authentication Refactoring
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
- [ ] Create `packages/core/src/auth` directory.
- [ ] Move files and update imports.
- [ ] Ensure `keycloak-js` dependency is added to `packages/core/package.json`.

#### [Task] Implement AuthManager Service Class in Core
**Description:** Refactor `AuthService.ts` into a class in `core` that manages the auth lifecycle.
- [ ] Create `AuthManager` class in `core`.
- [ ] Implement methods: `login`, `logout`, `checkSession`, `refreshToken`.
- [ ] Implement `validateToken` and `handleLogout`.

#### [Task] Integrate Client App with Core AuthManager
**Description:** Update the frontend client to use the new `AuthManager` from `core` and remove local `AuthService`.
- [ ] Remove local `AuthService.ts`.
- [ ] Update `App.tsx` to import `AuthManager` from `@digital-assistant/core`.
- [ ] Verify application startup and auth flow.

---
---

# [Epic 2] State Management & Business Logic Migration

**Parent:** [Epic] UI Application Refactoring & Implementation
**Project:** UI Migration
**Project Number:** 10
**Labels:** epic, migration, core, state, forms

## Objective
Migrate the "brain" of the application. This involves switching the Global Redux store to the Core implementation and extracting complex form logic (validation, data handling) into reusable React Hooks.

## High-Level Architecture
This diagram shows the unidirectional data flow where the Client UI never modifies state directly, but interacts through Core Hooks and the Core Store.

```mermaid
graph LR
    subgraph "Client UI"
        Component[React Component]
    end
    
    subgraph "@digital-assistant/core"
        Hook[Custom Hooks e.g., useStepForm]
        Validation[Validation Logic]
        Store[Redux Store]
        Slices[State Slices]
    end

    Component -->|Interacts| Hook
    Hook -->|Validates| Validation
    Hook -->|Dispatches| Store
    Store -->|Updates| Slices
    Slices -->|Selects Data| Component
```

## Scope
- **State Management**: Switch client to use the existing Redux store in `core`.
- **Form Handling**: Migrate form state logic, validation, and submission handlers to `core` hooks.

## Success Criteria
- Client application uses the Redux store from `@digital-assistant/core`.
- Local `src/redux` directory is removed.
- Complex form logic is encapsulated in `useStepForm`.

### Epic Acceptance Criteria
```gherkin
Feature: State and Logic Migration
  As a developer
  I want business logic separated from UI components
  So that I can test logic in isolation and reuse it

  Scenario: State Updates
    Given the user performs an action
    When the action is dispatched
    Then the Core Store should update
    And the UI should reflect the change
```

---

## [Story] Unify Global State Management
**Parent:** [Epic 2] State Management & Business Logic Migration
**Labels:** story, state, redux, core

### User Story
As a developer, I want to switch the client application to use the existing Redux store in the core package to eliminate code duplication and ensure consistency.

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
**Description:** Verify that `packages/core/src/store` contains all necessary slices (`user`, `editing`, etc.) and matches the functionality of local `src/redux`.
- [ ] Compare `src/redux/editingStep.ts` with `packages/core/src/store/slices/editingSlice.ts`.
- [ ] Compare `src/redux/validation.ts` with `packages/core/src/store/slices/validationSlice.ts`.

#### [Task] Inject Core Store into Client Application
**Description:** Update `src/index.tsx` to provide the store from `core`.
- [ ] Import `store` from `@digital-assistant/core`.
- [ ] Wrap app with `<Provider store={store}>`.
- [ ] Update components to use hooks (`useAppDispatch`, `useAppSelector`) from core.

#### [Task] Decommission Legacy Redux Directory
**Description:** Remove the redundant `src/redux` directory.
- [ ] Delete `src/redux` directory.
- [ ] Verify no local imports remain.

---

## [Story] Extract Step Editing Logic to Core Hooks
**Parent:** [Epic 2] State Management & Business Logic Migration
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
- [ ] Identify state variables (`stepEditValue`, `tooltip`) and handlers.
- [ ] Create `useStepForm` hook returning state and handlers.
- [ ] Move `profanityCheck` and other service calls to be managed by the hook.

#### [Task] Refactor EditableStepForm to Consume Hook
**Description:** Update `EditableStepForm.tsx` to use the new `useStepForm` hook.
- [ ] Import `useStepForm` from `@digital-assistant/core`.
- [ ] Replace local state and handlers with hook values.
- [ ] Ensure UI behaves exactly as before.

---
---

# [Epic 3] Shared UI Services & Utilities Migration

**Parent:** [Epic] UI Application Refactoring & Implementation
**Project:** UI Migration
**Project Number:** 11
**Labels:** epic, migration, core, ui-services

## Objective
Migrate isolated UI services that interact with browser APIs (Speech Recognition) or global UI overlays (Notifications) to ensure they work independently of the specific UI framework.

## High-Level Architecture
This diagram illustrates the "Service Layer" pattern where Core provides framework-agnostic wrappers for Browser APIs and DOM manipulation.

```mermaid
graph TD
    subgraph "Client"
        UI[UI Components]
    end
    
    subgraph "@digital-assistant/core"
        Speech[SpeechManager]
        Notify[NotificationUtil]
    end
    
    subgraph "Environment / Browser"
        WebAPI[Web Speech API]
        Shadow[Shadow DOM Root]
    end

    UI -->|Triggers| Speech
    UI -->|Triggers| Notify
    Speech -->|Wraps| WebAPI
    Notify -->|Injects into| Shadow
```

## Scope
- **Notifications**: Migrate notification logic to `core`.
- **Speech to Text**: Migrate speech recognition logic and language configurations to `core`.

## Success Criteria
- Notifications can be triggered via SDK without Ant Design dependency.
- Speech logic is centralized in `SpeechManager`.

## Epic Acceptance Criteria
```gherkin
Feature: Shared UI Services
  As a developer
  I want utilities like notifications and speech to be framework-agnostic
  So that I can use them in any host environment (Web, Extension, Mobile)

  Scenario: Notification Independence
    Given a non-React environment (e.g., plain JavaScript or Shadow DOM)
    When the core notification service is invoked
    Then the notification should render correctly without crashing
    And it should look consistent with the main application

  Scenario: Speech Service Abstraction
    Given the application is running in a supported browser
    When the speech recognition service is initialized
    Then it should abstract the browser-specific API (webkit vs standard)
    And emit standard events that the UI can consume
```

---

## [Story] Decouple Notification System from UI Framework
**Parent:** [Epic 3] Shared UI Services & Utilities Migration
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
  Then a notification should appear on the screen (e.g., via SweetAlert2)
```

### Technical Tasks
#### [Task] Harden Core Notification Utility for Shadow DOM
**Description:** Ensure `packages/core/src/util/notification/addNotification.ts` is robust and handles Shadow DOM injection correctly.
- [ ] Verify `sweetalert2` integration.
- [ ] Test Shadow DOM injection logic.

#### [Task] Replace Client Notification Calls with Core SDK
**Description:** Replace usage of `src/util/addNotification.ts` with `@digital-assistant/core`'s `addNotification`.
- [ ] Update imports in all files.
- [ ] Remove local `src/util/addNotification.ts`.

---

## [Story] Abstract Speech Recognition Service to Core
**Parent:** [Epic 3] Shared UI Services & Utilities Migration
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
- [ ] Create `packages/core/src/config/languages.ts`.
- [ ] Export from `packages/core/index.ts`.

#### [Task] Implement SpeechManager Service Wrapper
**Description:** Create `SpeechManager` in `packages/core/src/services` to wrap `webkitSpeechRecognition`.
- [ ] Create `SpeechManager` class.
- [ ] Implement `start(language)` and `stop()`.
- [ ] Handle browser compatibility checks.

#### [Task] Connect MicButton and LanguageSelect to Core Speech Services
**Description:** Update client components to use core speech services.
- [ ] Update `LanguageSelect` to import languages from core.
- [ ] Update `MicButton` to use `SpeechManager`.
