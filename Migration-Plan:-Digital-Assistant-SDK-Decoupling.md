### **Migration Plan: Digital Assistant SDK Decoupling**

This plan is structured into three distinct phases:
1.  **Phase 1: Core SDK (`@digital-assistant/core`) Creation:** Isolate and package the business logic.
2.  **Phase 2: React Application Refactoring:** Adapt the existing UI to consume the new SDK.
3.  **Phase 3: Documentation & Tooling:** Ensure the new architecture is easy to use and maintain.

---

### **Phase 1: Creating the Core SDK (`@digital-assistant/core`)**

The primary objective here is to extract all the logic not directly tied to the React component lifecycle into a framework-agnostic vanilla TypeScript library.

**1. Project Setup & Scaffolding:**
    *   Initialize a new TypeScript project for the SDK.
    *   Set up a build system (like webpack or Rollup) to compile the TypeScript code into a distributable format (e.g., UMD, ESM).
    *   Configure `tsconfig.json` for a library build (stricter type checking, declaration file generation).
    *   Establish a testing framework (like Jest or Vitest) with a focus on unit and integration tests.

**2. Identifying and Migrating Core Modules:**
    *   **Event Recording Logic:**
        *   Isolate the code responsible for capturing user events (clicks, key presses, etc.). This includes the event listeners and the logic that serializes event data.
        *   Abstract away any direct DOM manipulation that's tied to the UI's state (e.g., showing a "recording" banner). Instead, the SDK should emit events or use callbacks.
    *   **Replay Engine:**
        *   Extract the logic that takes a sequence of recorded events and simulates them.
        *   Ensure the replay mechanism is self-contained and does not depend on any React-specific state management.
    *   **State Management:**
        *   If there's any global state (e.g., recording status, current session data), migrate it from React Context or other hooks into a simple, observable state pattern within the SDK. This could be a simple publish/subscribe model or a lightweight state machine.
    *   **Storage & Persistence:**
        *   Abstract all interactions with `chrome.storage` or `localStorage` into a dedicated `Storage` module within the SDK. The SDK should not know *where* it's being stored, just that there's a persistence layer.

**3. Defining the Public API (The "Contract"):**
    *   This is the most critical step. We need to define the entry points for the SDK. This will be the interface your integrators (including your own React app) will use.
    *   **Key API Methods:**
        *   `startRecording()`
        *   `stopRecording()`
        *   `replaySession(sessionData)`
        *   `getSessionHistory()`
        *   `configure(options)`
    *   **Event Emitter / Callbacks:**
        *   The SDK should provide a way to subscribe to key events, such as:
            *   `onRecordingStarted`
            *   `onRecordingStopped`
            *   `onEventRecorded`
            *   `onReplayStarted`
            *   `onReplayFinished`

**4. Packaging and Publishing:**
    *   Configure `package.json` with the correct entry points and type definitions.
    *   Set up a process to publish this package, likely to a private NPM registry (like GitHub Packages or a self-hosted solution).

---

### **Phase 2: Refactoring the React UI Application**

Now, we treat our own React application as a "customer" of the new SDK.

**1. Dependency Integration:**
    *   Remove the now-extracted core logic from the React project.
    *   Add the new `@digital-assistant/core` package as a dependency.

**2. UI Component Refactoring:**
    *   All UI components should be "dumb" components that react to state and props. The business logic will be gone.
    *   **Example: The "Record" Button**
        *   **Before:** The `onClick` handler contained the logic to start capturing events.
        *   **After:** The `onClick` handler will simply call `DigitalAssistantSDK.startRecording()`.
    *   **State Synchronization:**
        *   Use React hooks (`useState`, `useEffect`) to subscribe to the SDK's events.
        *   For example, a `useEffect` hook will listen to `onRecordingStarted` and `onRecordingStopped` from the SDK to update a local `isRecording` state variable, which in turn controls the UI (e.g., changing the button's text or color).

**3. Application Entry Point (`index.tsx` or `App.tsx`):**
    *   This is where you will initialize the SDK.
    *   You might wrap the SDK's instance in a React Context to make it easily accessible to all components without prop drilling. This is a clean way to integrate a non-React library into a React application.

---

### **Phase 3: Documentation & Tooling**

A great SDK is only as good as its documentation.

**1. SDK Documentation:**
    *   **API Reference:** Use a tool like TSDoc to generate documentation directly from the TypeScript source code.
    *   **Usage Guides:** Write clear, concise guides for common use cases:
        *   "Getting Started: How to initialize the SDK."
        *   "How to build a custom recording UI."
        *   "How to replay a session."
    *   **Framework-Specific Examples:** Provide simple, runnable examples for React, Angular, and Vue to demonstrate how to integrate the SDK.

**2. Developer Tooling:**
    *   **Clear Build Process:** Document the build and publishing process for the SDK.
    *   **Contribution Guidelines:** If this is an open project, establish guidelines for contributions, including code style (ESLint, Prettier) and testing requirements.

This structured approach will ensure a clean separation of concerns and result in a robust, flexible, and maintainable system.

What are your initial thoughts on this plan? We can adjust it and then dive deeper into any specific phase you'd like to tackle first.