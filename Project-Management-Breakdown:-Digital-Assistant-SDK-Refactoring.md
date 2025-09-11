---

### **Project Management Breakdown: Digital Assistant SDK Refactoring**

### **Epic 1: Develop and Package the Framework-Agnostic Core SDK (`@digital-assistant/core`)**

**Goal:** To create a standalone, testable, and reusable library that contains all the core business logic of the Digital Assistant, completely independent of any UI framework.

---

#### **DA-CORE-01: Setup SDK Project Environment**
*   **Story:** As a developer, I want a new TypeScript project for the SDK, configured with a build system, testing framework, and linting rules, so that I have a robust foundation for development.

*   **Tasks:**
    *   **[Task] Initialize a new `package.json` and install dependencies**
        *   **Objective:** To create the basic file structure and install the essential tools for development.
        *   **Instructions:** Create a new directory, run `npm init`, and install `typescript`, `jest`, `ts-jest`, `@types/jest`, `eslint`, `prettier`, `webpack`, `webpack-cli`, and `ts-loader` as development dependencies. Create `src/` and `tests/` directories.
        *   **Dependencies:** None.
        *   **Acceptance Criteria:** A `package.json` file exists with all listed dependencies. `src/` and `tests/` directories are created.

    *   **[Task] Configure `tsconfig.json` for a library build**
        *   **Objective:** To configure the TypeScript compiler for a professional library build, ensuring type safety and compatibility.
        *   **Instructions:** Initialize `tsconfig.json` (`npx tsc --init`). Modify the configuration to enable `"strict": true`, `"declaration": true` (for type definitions), and set `"outDir": "./dist"`.
        *   **Dependencies:** First task must be complete.
        *   **Acceptance Criteria:** The `tsconfig.json` file is configured correctly for a strict, declaration-emitting library build.

    *   **[Task] Set up Jest/Vitest configuration for unit testing**
        *   **Objective:** To configure the testing framework to work seamlessly with TypeScript.
        *   **Instructions:** Create a `jest.config.js` file. Configure it to use the `ts-jest` preset to enable testing of `.ts` files directly.
        *   **Dependencies:** First task must be complete.
        *   **Acceptance Criteria:** Running the test script (`npm run test`) successfully executes a sample test file without errors.

    *   **[Task] Create a basic build process and confirm it works**
        *   **Objective:** To ensure the project can be compiled from TypeScript to distributable JavaScript.
        *   **Instructions:** Create a `webpack.config.js` to bundle the library. Create a simple "hello world" function in `src/index.ts`. Add a `build` script to `package.json` that runs webpack.
        *   **Dependencies:** All previous tasks in this story.
        *   **Acceptance Criteria:** Running `npm run build` compiles the `src/` directory and outputs a JavaScript bundle in the `dist/` directory without errors.

---

#### **DA-CORE-02: Extract and Refactor Event Recording Logic**
*   **Story:** As a developer, I need to migrate the event recording logic from the original codebase into the SDK and remove all React/Redux dependencies.

*   **Tasks:**
    *   **[Task] Identify and copy the relevant recording modules from the original repo**
        *   **Objective:** To gather all related code into the new SDK project for a focused refactoring effort.
        *   **Instructions:** Locate all Redux thunks, reducers, and utility functions related to event recording. Copy this code into a temporary `legacy` folder within the SDK project for reference.
        *   **Dependencies:** DA-CORE-01.
        *   **Acceptance Criteria:** All original recording logic is present within the SDK project for reference purposes.

    *   **[Task] Refactor the code to remove dispatch calls and Redux-specific patterns**
        *   **Objective:** To rewrite the recording logic as a pure, framework-agnostic TypeScript class.
        *   **Instructions:** Create a new `EventRecorder` class. Go through the legacy code and reimplement the logic, replacing `dispatch(action)` calls with an internal state manager and removing any reliance on `getState()` or other Redux patterns.
        *   **Dependencies:** DA-CORE-04 (Internal State Management story).
        *   **Acceptance Criteria:** The final `EventRecorder` module has zero imports from `redux` or `react-redux` and is fully self-contained.

    *   **[Task] Implement event capturing logic using a pure, internal event emitter or callback system**
        *   **Objective:** To ensure the module can communicate its findings (captured events) without being tied to a specific state library like Redux.
        *   **Instructions:** The `EventRecorder` should use an internal pub/sub model or accept callbacks to notify the main SDK class when a new event has been captured.
        *   **Dependencies:** Previous task in this story.
        *   **Acceptance Criteria:** The `EventRecorder` can signal captured events to other parts of the SDK without any hard-coded dependencies.

    *   **[Task] Write comprehensive unit tests for the Event Recorder module**
        *   **Objective:** To guarantee the reliability and correctness of the refactored recording logic in isolation.
        *   **Instructions:** Using Jest and a mocked DOM (JSDOM), write tests to verify that `start()` attaches listeners, simulated DOM events are captured and serialized correctly, and `stop()` removes all listeners.
        *   **Dependencies:** All previous tasks in this story.
        *   **Acceptance Criteria:** Unit test coverage for the `EventRecorder` is above 90%, and all tests pass.

---

#### **DA-CORE-03: Extract and Refactor Replay Engine Logic**
*   **Story:** As a developer, I need to migrate the replay engine from the original codebase into the SDK, ensuring it can operate on a given DOM without any framework dependencies.

*   **Tasks:**
    *   **[Task] Isolate and refactor the replay logic from Redux thunks**
        *   **Objective:** To create a self-contained `ReplayEngine` class that is free of framework dependencies.
        *   **Instructions:** Copy the original replay logic for reference. Create a new `ReplayEngine` class that accepts a list of serialized events and is responsible for dispatching them programmatically onto the DOM.
        *   **Dependencies:** DA-CORE-01.
        *   **Acceptance Criteria:** The `ReplayEngine` class is implemented and has no dependencies on Redux or React.

    *   **[Task] Write unit tests for the Replay Engine**
        *   **Objective:** To verify that the engine can accurately simulate a sequence of user events on a mocked DOM.
        *   **Instructions:** Create tests that provide a mock list of events to the engine. Assert that the correct `dispatchEvent` calls are made on mock DOM elements in the correct sequence and with the correct timing.
        *   **Dependencies:** Previous task in this story.
        *   **Acceptance Criteria:** Tests pass, verifying the accurate simulation of clicks, key presses, and other core events.

---

#### **DA-CORE-04: Implement SDK-Internal State Management**
*   **Story:** As the SDK, I need a self-contained state management system (e.g., using a simple pub/sub model) to manage states like `isRecording` and `isReplaying`, without relying on Redux.

*   **Tasks:**
    *   **[Task] Design and implement a lightweight pub/sub state manager**
        *   **Objective:** To build a simple, efficient state store that can hold state and notify subscribers of changes.
        *   **Instructions:** Create a `StateManager` class with a private state object, a `setState` method, and `subscribe`/`unsubscribe` methods to manage a list of listener callbacks. `setState` should trigger all listeners.
        *   **Dependencies:** DA-CORE-01.
        *   **Acceptance Criteria:** The `StateManager` is fully implemented and unit-tested to prove it can reliably manage state and notify listeners.

---

#### **DA-CORE-05: Create an Abstracted Storage Layer**
*   **Story:** As a developer, I need to create a storage abstraction layer that handles interactions with browser storage so that the core logic is not tied to a specific storage mechanism.

*   **Tasks:**
    *   **[Task] Define a generic storage interface and a default adapter**
        *   **Objective:** To decouple the SDK from a specific storage implementation like `localStorage`.
        *   **Instructions:** Define a TypeScript interface `IStorageAdapter` with methods like `getItem(key)` and `setItem(key, value)`. Create a default `LocalStorageAdapter` class that implements this interface.
        *   **Dependencies:** DA-CORE-01.
        *   **Acceptance Criteria:** The interface is defined, and the `LocalStorageAdapter` is implemented and unit-tested. The SDK is designed to accept any adapter that implements the interface.

---

#### **DA-CORE-06: Define and Implement the Public API Facade**
*   **Story:** As an SDK developer, I must define and implement a clear, public-facing API that serves as the single entry point for consumers, hiding all internal complexity.

*   **Tasks:**
    *   **[Task] Define TypeScript interfaces for the public methods**
        *   **Objective:** To create a formal, type-safe contract for the SDK's public surface area.
        *   **Instructions:** In a `types.ts` file, define the main `IDigitalAssistant` interface, listing all public methods (`initialize`, `startRecording`, etc.) and their signatures. Also, define supporting types like `DigitalAssistantConfig`.
        *   **Dependencies:** Clear understanding of all required features.
        *   **Acceptance Criteria:** All public-facing types and interfaces are fully defined with TSDoc comments.

    *   **[Task] Create a main DigitalAssistant class that implements the facade**
        *   **Objective:** To create the main entry point class that consumers will use, wiring it to all internal modules.
        *   **Instructions:** Create the `DigitalAssistant` class in `src/index.ts`. In its constructor, instantiate internal modules like `EventRecorder` and `StateManager`. Implement all public methods by delegating calls to these internal modules.
        *   **Dependencies:** All preceding `DA-CORE` stories.
        *   **Acceptance Criteria:** The class correctly implements the `IDigitalAssistant` interface and orchestrates the internal modules.

    *   **[Task] Implement the `subscribe()` method to allow consumers to listen for state changes**
        *   **Objective:** To provide a clean, official way for consumers to react to state changes within the SDK.
        *   **Instructions:** The `subscribe()` method on the `DigitalAssistant` class should be a pass-through to the `subscribe()` method of the internal `StateManager` instance.
        *   **Dependencies:** DA-CORE-04, and previous tasks in this story.
        *   **Acceptance Criteria:** Consumers can successfully subscribe to and receive state updates from the SDK.

    *   **[Task] Write integration tests that cover the public API surface**
        *   **Objective:** To test the SDK from a consumer's perspective, ensuring all public methods work together as expected.
        *   **Instructions:** Create integration tests that instantiate the main `DigitalAssistant` class. Test full user flows, such as calling `startRecording()`, simulating events, calling `stopRecording()`, and verifying the final state.
        *   **Dependencies:** All previous tasks in this story.
        *   **Acceptance Criteria:** Integration tests pass, covering the main user flows from initialization to data persistence.

---

#### **DA-CORE-07: Integrate Backend Services (API, Auth)**
*   **Story:** As the SDK, I need a configurable API service layer that can make authenticated calls to the backend using a provided JWT.

*   **Tasks:**
    *   **[Task] Implement an API service layer for handling HTTP requests**
        *   **Objective:** To centralize all backend communication in a dedicated, testable module.
        *   **Instructions:** Create an `ApiService` class that accepts a JWT and base URL during initialization. Implement methods like `getFlows` and `saveFlow` that use `fetch` or `axios` to make authenticated API calls.
        *   **Dependencies:** DA-CORE-01.
        *   **Acceptance Criteria:** The `ApiService` is implemented and unit-tested with mocked HTTP requests to verify correct header and payload construction.

---

#### **DA-CORE-08: Configure and Finalize SDK Packaging**
*   **Story:** As a developer, I need to configure the build system to output distributable formats (ESM, UMD) and publish the package to a private NPM registry.

*   **Tasks:**
    *   **[Task] Configure the build process for distribution**
        *   **Objective:** To produce professional, optimized bundles for consumption in different JavaScript environments.
        *   **Instructions:** Configure Webpack to output multiple bundle types (UMD for browsers, ESM for modern bundlers). Ensure `package.json` has correct `main`, `module`, and `types` fields.
        *   **Dependencies:** DA-CORE-01.
        *   **Acceptance Criteria:** `npm run build` generates all required bundles and type definition files in the `dist/` directory.

---
---

### **Epic 2: Refactor the React Client to Consume the Core SDK**

**Goal:** To transform the existing React application from a monolithic structure to a pure presentation layer that delegates all business logic to the newly created `@digital-assistant/core` SDK.

---

#### **DA-UI-01: Integrate the New Core SDK**
*   **Story:** As a developer, I want to remove the old business logic files from the React project and add the `@digital-assistant/core` package as a dependency.

*   **Tasks:**
    *   **[Task] Install the SDK and remove obsolete logic files**
        *   **Objective:** To perform the initial migration step by swapping the old logic for the new SDK package.
        *   **Instructions:** Run `npm install @digital-assistant/core`. Identify and delete all Redux thunks, reducers, and actions that are now handled by the SDK.
        *   **Dependencies:** Epic 1 must be complete.
        *   **Acceptance Criteria:** The SDK is a dependency, the old logic files are gone, and the application compiles (though it will have runtime errors).

---

#### **DA-UI-02: Initialize SDK on Application Startup**
*   **Story:** As a developer, I need to initialize the SDK when the application loads, providing it with the necessary configuration, including the JWT from Keycloak.

*   **Tasks:**
    *   **[Task] Instantiate and configure the SDK instance in the app root**
        *   **Objective:** To create a single, shared instance of the SDK for the entire application.
        *   **Instructions:** In the main `App.tsx` component, after Keycloak has authenticated and provided a JWT, create a new instance of the `DigitalAssistant` class and call its `initialize()` method with the token.
        *   **Dependencies:** DA-UI-01.
        *   **Acceptance Criteria:** A single SDK instance is created and configured on app load.

---

#### **DA-UI-03: Refactor UI State to Sync with SDK State**
*   **Story:** As a developer, I need to replace Redux subscriptions for business state with a mechanism to subscribe to the SDK's state, ensuring the UI always reflects the SDK's status.

*   **Tasks:**
    *   **[Task] Create a React Context and Provider for the SDK instance**
        *   **Objective:** To make the single SDK instance available to all components without prop drilling.
        *   **Instructions:** Create an `SdkContext` and `SdkProvider`. The provider will hold the initialized SDK instance in its state and make it available to all children via the context. Wrap the main application with this provider.
        *   **Dependencies:** DA-UI-02.
        *   **Acceptance Criteria:** Any component in the tree can access the SDK instance via `useContext(SdkContext)`.

    *   **[Task] Create a custom hook to access the SDK and its state**
        *   **Objective:** To create a simple, reusable API for components to interact with the SDK.
        *   **Instructions:** Create a `useSdk()` hook that simply returns the SDK instance from the context. Create a `useSdkState()` hook that uses `useEffect` to subscribe to the SDK's state changes and returns the latest state, ensuring it unsubscribes on cleanup.
        *   **Dependencies:** Previous task in this story.
        *   **Acceptance Criteria:** Components can get the SDK instance with `useSdk()` and get reactive state updates with `useSdkState()`.

---

#### **DA-UI-04: Refactor Recording/Replay UI Controls**
*   **Story:** As a user, I want to start, stop, and replay flows using UI buttons that now call the appropriate methods on the Core SDK instead of dispatching Redux actions.

*   **Tasks:**
    *   **[Task] Replace Redux `dispatch` calls with SDK method calls**
        *   **Objective:** To rewire UI event handlers to the new SDK.
        *   **Instructions:** In components with controls like "Record", use the `useSdk()` hook to get the SDK instance. Change `onClick` handlers from `dispatch(action)` to `sdk.startRecording()`.
        *   **Dependencies:** DA-UI-03.
        *   **Acceptance Criteria:** All UI controls for core features call methods on the SDK instead of dispatching Redux actions.

---

#### **DA-UI-05: Refactor Dashboard to Fetch Data via SDK**
*   **Story:** As a user, I want to see my list of saved flows on the dashboard, with the data being fetched through the SDK's API layer.

*   **Tasks:**
    *   **[Task] Update data fetching logic to use the SDK**
        *   **Objective:** To replace the dashboard's Redux-based data fetching with the SDK.
        *   **Instructions:** In the dashboard's `useEffect` hook, call `sdk.getFlows()`. Use the `useSdkState()` hook to get the list of flows from the SDK's state for rendering.
        *   **Dependencies:** DA-UI-03.
        *   **Acceptance Criteria:** The dashboard successfully fetches and renders data using the SDK.

---

#### **DA-UI-06: Remove Redundant Redux State and Thunks**
*   **Story:** As a developer, I want to conduct a final cleanup to remove all the now-obsolete Redux reducers, actions, and thunks related to the core business logic.

*   **Tasks:**
    *   **[Task] Audit and delete obsolete Redux store modules**
        *   **Objective:** To complete the migration by removing all legacy code from the Redux store.
        *   **Instructions:** Thoroughly audit the Redux store. Delete all slices, reducers, and thunks that manage state now handled by the SDK. Update the root reducer.
        *   **Dependencies:** DA-UI-04, DA-UI-05.
        *   **Acceptance Criteria:** The Redux store is significantly smaller and contains only UI-specific state. The application functions correctly.

---
---

### **Epic 3: Establish Comprehensive SDK Documentation and Developer Tooling**

**Goal:** To ensure the new SDK is easy to understand, integrate, and contribute to, for both internal developers and external customers.

---

#### **DA-DOC-01: Generate Automated API Reference Documentation**
*   **Story:** As an integrating developer, I want to browse a detailed API reference website so that I can understand all the public methods, types, and interfaces available in the SDK.

*   **Tasks:**
    *   **[Task] Set up and configure TypeDoc for automated documentation**
        *   **Objective:** To automate the creation of a professional API reference from source code comments.
        *   **Instructions:** Install `typedoc`. Add a `docs` script to `package.json`. Ensure all public methods and types in the SDK have high-quality TSDoc comments.
        *   **Dependencies:** Epic 1.
        *   **Acceptance Criteria:** Running `npm run docs` generates a complete and accurate HTML documentation site.

---

#### **DA-DOC-02: Write "Getting Started" and Usage Guides**
*   **Story:** As a new integrator, I need clear "Getting Started" guides for initializing the SDK and performing common tasks (like recording and replaying).

*   **Tasks:**
    *   **[Task] Write core guides for installation, initialization, and usage**
        *   **Objective:** To provide human-readable, task-oriented documentation for the most common use cases.
        *   **Instructions:** Create Markdown files for "Getting Started" and "Usage." Include clear code snippets for installation, initialization, subscribing to state, recording, and replaying.
        *   **Dependencies:** Epic 1.
        *   **Acceptance Criteria:** A new developer can successfully use the SDK's main features by following the guides.

---

#### **DA-DOC-03: Create Example Integration Projects**
*   **Story:** As a customer developer, I want to see simple, runnable example projects for React, Angular, and Vue so I can quickly learn how to use the SDK in my preferred framework.

*   **Tasks:**
    *   **[Task] Create a minimal, working React example application**
        *   **Objective:** To provide a practical, runnable demonstration of a React integration.
        *   **Instructions:** Use `create-react-app` to scaffold a new project. Install and integrate the SDK, building a minimal UI to demonstrate its core features.
        *   **Dependencies:** Epic 1.
        *   **Acceptance Criteria:** The React example app is fully functional and documented in a README.

---

#### **DA-DOC-04: Set Up a CI/CD Pipeline for the SDK**
*   **Story:** As the core team, we need an automated pipeline that runs tests, builds, and publishes new versions of the SDK to the NPM registry to ensure quality and streamline releases.

*   **Tasks:**
    *   **[Task] Configure a CI pipeline for automated testing and linting**
        *   **Objective:** To ensure code quality and prevent regressions on every code change.
        *   **Instructions:** Using GitHub Actions (or similar), create a workflow that runs on every pull request. The workflow must install dependencies and run the `lint` and `test` scripts.
        *   **Dependencies:** DA-CORE-01.
        *   **Acceptance Criteria:** Pull requests that fail the linting or testing checks are automatically blocked from merging.

    *   **[Task] Configure a CD pipeline for automated NPM publishing**
        *   **Objective:** To automate the release process and reduce human error.
        *   **Instructions:** Create a separate deployment workflow that triggers on the creation of a new Git tag (e.g., `v1.2.3`). The workflow will build the package and publish it to the NPM registry using a secret token.
        *   **Dependencies:** Previous task in this story, DA-CORE-08.
        *   **Acceptance Criteria:** Pushing a new version tag to the repository automatically publishes a new version of the package to NPM.