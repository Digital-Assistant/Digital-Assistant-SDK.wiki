### **Digital Assistant - Decoupled SDK Architecture**

This diagram shows how different UI applications (React, Angular, etc.) consume the `@digital-assistant/core` SDK, which handles all the business logic and interacts with the browser environment.


```mermaid
graph TD
    subgraph Browser
        WebPageDOM["Web Page (Target)<br/>(for Record/Replay)"]
        
        subgraph "Consuming UI Application"
            ReactUI["**React UI Application**"]
            subgraph "UI Components & Views"
                Dashboard["Dashboard (Flow List, Search)"]
                Editor["Flow Editor UI"]
                PermissionsUI["Permissions/Sharing Modal"]
                Navbar["Navbar (Language Selector)"]
            end
            KeycloakJS["keycloak-js Library"]
            i18n["i18next Instance"]
            
            ReactUI --> Dashboard & Editor & PermissionsUI & Navbar
        end
    end

    subgraph "Framework-Agnostic Library"
        CoreSDK["**Digital Assistant Core SDK**<br/><br/>**Public API (Facade)**<br/>(initialize, subscribe, getFlows, saveFlow, etc.)<br/><br/>**Internal Modules:**<br/>- API Service Layer (HTTP)<br/>- DOM Engine (Record/Replay)<br/>- Speech Engine (STT/Profanity)<br/>- **Feature Flag Management**<br/><br/>**Internal Redux Store**<br/>(Single Source of Truth)"]
    end
    
    subgraph "Backend Services"
        APIServer["Digital Assistant API<br/>(Flows, Permissions, Flags, etc.)"]
        KeycloakServer["Keycloak Auth Server"]
    end

    %% --- UI to SDK Interactions ---
    ReactUI -- "Calls methods<br/>e.g., sdk.getFlows()" --> CoreSDK
    CoreSDK -- "Publishes state updates via<br/>subscribe(callback)" --> ReactUI
    KeycloakJS -- "Provides JWT to" --> ReactUI

    %% --- SDK to Backend Interactions ---
    CoreSDK -- "Makes authenticated API calls" --> APIServer
    CoreSDK -- "Validates JWT provided during initialize()" --> KeycloakServer
    CoreSDK -- "Interacts with DOM for record/replay" <--> WebPageDOM
```


### **Key Architectural Flows**

#### Flow 1: Recording a New Session

1.  **User Action:** A user clicks the "Record" button in the **React UI Application**.
2.  **API Call:** The component's `onClick` handler calls the `sdk.startRecording()` method on the **Public API Interface** of the `@digital-assistant/core` SDK.
3.  **Internal SDK Logic:**
    *   The **State Management** module updates its internal state to `isRecording = true`.
    *   The SDK emits an `onRecordingStarted` event.
    *   The **Event Recorder** module attaches listeners to the **DOM** to capture clicks and other interactions.
4.  **UI Update (Event-Driven):**
    *   The **React UI Application**, which is subscribed to SDK events, receives the `onRecordingStarted` event.
    *   It updates its own state (e.g., `setRecording(true)`), causing the UI to re-render (e.g., the button turns red).
5.  **Data Persistence:** As the user interacts with the page, the **Event Recorder** sends event data to the **Storage Abstraction** module, which saves it via the **Browser Storage** APIs.

#### Flow 2: Replaying a Session

1.  **User Action:** The user selects a session and clicks "Replay" in the **React UI Application**.
2.  **API Call:** The UI component calls `sdk.replaySession(sessionData)` on the **Public API Interface**.
3.  **Internal SDK Logic:**
    *   The **State Management** module sets `isReplaying = true`.
    *   The **Replay Engine** takes the `sessionData` and starts dispatching events to the **DOM** in sequence to simulate the recorded actions.
4.  **UI Update:** The SDK emits events like `onReplayStarted` or `onReplayFinished`. The **React UI** listens for these to show progress or completion status to the user.

### **Summary of Benefits from this Architecture:**

*   **Separation of Concerns:** The UI (React) is only responsible for presentation and user interaction. The SDK is solely responsible for the business logic of recording and replaying.
*   **Reusability:** The `@digital-assistant/core` can be published as an NPM package and reused across any JavaScript project (React, Angular, Vue, or even vanilla JS).
*   **Testability:** The core SDK can be tested in isolation with unit tests, independent of any UI framework. This makes testing more robust and reliable.
*   **Flexibility:** Customers can now build completely custom UIs by simply consuming the SDK, which was the primary objective.

This diagram should serve as a solid blueprint for the refactoring effort. Let me know which part you'd like to break down next. We could start by defining the specific TypeScript types and interfaces for the Public API.