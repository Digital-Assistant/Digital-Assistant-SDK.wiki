### **Digital Assistant - Decoupled SDK Architecture**

This diagram shows how different UI applications (React, Angular, etc.) consume the `@digital-assistant/core` SDK, which handles all the business logic and interacts with the browser environment.


```mermaid
graph TD
    subgraph "UI / Presentation Layer"
        direction LR
        subgraph "React Application"
            ReactUI["React Components<br/>(Dashboard, Editor, Modals)"]
            i18n["i18next Instance"]
        end
        KeycloakJS["keycloak-js Library"]
    end

    subgraph "Core SDK: @digital-assistant/core"
        CoreSDK["<strong>Public API (Facade)</strong><br/>- initialize(config)<br/>- subscribe(callback)<br/>- startRecording()<br/>- replayFlow()<br/>- getFlows()"]
        
        subgraph "Internal SDK Modules"
            ApiService["API Service Layer (HTTP)"]
            DomEngine["DOM Engine (Record/Replay)"]
            SpeechEngine["Speech Engine (STT)"]
            FeatureManager["Feature Flag Management"]
        end

        ReduxStore["Internal Redux Store<br/>(Single Source of Truth)"]

        CoreSDK --> ApiService & DomEngine & SpeechEngine & FeatureManager
        ApiService & DomEngine & SpeechEngine & FeatureManager --> ReduxStore
    end

    subgraph "Backend Services"
        direction LR
        APIServer["Digital Assistant API<br/>(Flows, Permissions, Flags)"]
        KeycloakServer["Keycloak Auth Server"]
    end
    
    subgraph "Browser Environment"
        WebPageDOM["Web Page DOM (Target)"]
    end

    %% --- FLOWS & INTERACTIONS ---

    %% Authentication Flow
    KeycloakServer -- "Authenticates User" --> KeycloakJS
    KeycloakJS -- "Provides JWT" --> ReactUI
    ReactUI -- "1. Initializes with JWT & config" --> CoreSDK

    %% UI to SDK Interaction (Unidirectional Data Flow)
    ReactUI -- "2. Calls methods (e.g., sdk.getFlows())" --> CoreSDK
    CoreSDK -- "4. Publishes state changes via subscribe()" --> ReactUI
    i18n -- "Provides translations" --> ReactUI

    %% SDK Internal & Backend Flow
    CoreSDK -- "3. Dispatches actions" --> ReduxStore
    ReduxStore -- "Updates state" --> ReduxStore
    ApiService -- "Makes authenticated API calls with JWT" --> APIServer
    FeatureManager -- "Fetches flags from" --> APIServer
    
    %% SDK to Browser Environment Interaction
    DomEngine -- "Attaches listeners / Dispatches events" <--> WebPageDOM
```

---

### **Key Architectural Flows**

These flows describe the step-by-step sequence of events for the primary operations of the application, referencing the components defined in the architecture diagram.

#### **Flow 1: Application Initialization & Authentication**

This is the startup sequence that occurs when a user first loads the application.

1.  **User Authentication:** The user accesses the application. The **React Application** detects that the user is not authenticated and uses the **`keycloak-js` Library** to redirect them to the **Keycloak Auth Server**.
2.  **Token Acquisition:** After a successful login, the **Keycloak Auth Server** redirects the user back to the application. The **`keycloak-js` Library** securely captures the user's JWT (JSON Web Token).
3.  **SDK Initialization:** The main **React Application** component now has the JWT. It initializes the core library by calling the `initialize({ jwt: '...' })` method on the **Core SDK's Public API**.
4.  **SDK Configuration:** The **Core SDK** stores the JWT internally. This token will be used by the **API Service Layer** to authenticate all future requests to the backend. The SDK is now ready for use.

#### **Flow 2: Fetching Data (e.g., User's Flows)**

This describes the standard unidirectional data flow for reading information from the backend.

1.  **User Action:** A user navigates to a page, which triggers a **React Component** (e.g., `Dashboard`) to mount.
2.  **API Call via SDK:** The component's `useEffect` hook calls a method on the **Public API**, such as `sdk.getFlows()`, to request the data it needs.
3.  **Backend Request:** The **Core SDK** delegates this call to its internal **API Service Layer**. This module constructs an HTTP request, attaches the stored JWT to the headers for authentication, and sends it to the **Digital Assistant API**.
4.  **State Update:** The **API Service Layer** receives the response from the backend. It then dispatches an action with the data as a payload to the internal **Redux Store** (e.g., `flows/fetchSuccess`).
5.  **UI Notification:** The **Redux Store** updates its state. The **Core SDK**'s subscription system automatically notifies all listeners (including the React UI) of this state change.
6.  **UI Re-render:** The **React Application**, listening via its subscription callback, receives the new state. React's state management hooks (like `useState` or a custom hook for the SDK) trigger a re-render of the relevant components, displaying the fetched flows to the user.

#### **Flow 3: Recording a New Flow**

This flow shows how the SDK interacts with the browser environment to capture user actions.

1.  **Initiate Recording:** The user clicks a "Record" button within the **React UI**. This triggers a call to the `sdk.startRecording()` method on the **Public API**.
2.  **State Change:** The SDK dispatches an action to its **Redux Store** to update the application state (e.g., `isRecording: true`). This change is published to the UI, which might update to show a "recording in progress" indicator.
3.  **DOM Interaction:** The **DOM Engine** module within the SDK is activated. It attaches event listeners directly to the target **Web Page DOM** to capture user interactions like clicks, keyboard input, etc.
4.  **Save Events:** As each interaction occurs, the **DOM Engine** captures, serializes, and dispatches actions to the **Redux Store** to add the event to the current session's data.
5.  **Persist Flow:** When the user stops recording (triggering `sdk.stopRecording()`), the SDK uses the **API Service Layer** to send the complete, serialized session data to the **Digital Assistant API** for persistence.

#### **Flow 4: Replaying an Existing Flow**

This flow is the reverse of recording, demonstrating how the SDK can drive the browser.

1.  **Initiate Replay:** The user selects a saved flow in the **React UI** and clicks "Replay". This calls the `sdk.replayFlow(flowData)` method on the **Public API**.
2.  **State Change:** The SDK updates its internal state in the **Redux Store** to `isReplaying: true`, and the UI is updated via the subscription.
3.  **DOM Interaction:** The **DOM Engine** takes the `flowData` object, which contains the list of recorded events.
4.  **Simulate Events:** The engine iterates through the events in sequence, programmatically dispatching them onto the **Web Page DOM**. This precisely simulates the original user's clicks, typing, and other actions.
5.  **Completion:** Once all events have been replayed, the **DOM Engine** dispatches a final action to set `isReplaying: false`. The SDK publishes a `replayFinished` event, allowing the **React UI** to notify the user that the process is complete.