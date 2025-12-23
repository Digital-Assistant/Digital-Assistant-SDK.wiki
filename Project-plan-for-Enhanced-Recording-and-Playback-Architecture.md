
### **Epic 1: Universal Element Schema & Discovery Foundation**
**Description:** Define the "Universal Element Object" (UEO) that allows the SDK to understand a UI component regardless of whether it is a Web `<div>`, a Windows `Button`, or a Mobile `View`.

#### **Epic Architecture (Class Diagram)**
```mermaid
classDiagram
    class UniversalElementObject {
        +String internalId
        +Map platformAttributes
        +Map contextualMetadata
        +List multiHeuristics
        +calculateFingerprint()
    }
    class MultiHeuristics {
        +String xpath
        +String cssSelector
        +String accessibilityId
        +String textContent
        +Coordinates visualBounds
    }
    UniversalElementObject *-- MultiHeuristics
```

*   **User Story 1.1:** As a developer, I want a standardized JSON schema for UI elements to ensure cross-platform compatibility.
    *   **User Story Diagram (JSON Structure Flow):**
    ```mermaid
    graph LR
        A[Raw UI Node] --> B{Schema Mapper}
        B --> C[UEO: Attributes]
        B --> D[UEO: Context]
        B --> E[UEO: Visuals]
        C & D & E --> F[Validated UEO JSON]
    ```
    *   **Issue 1.1.1: Design UEO Metadata Schema**
        *   *Subtasks:* Define core attributes (ID, Role, Name); Define context attributes (Parent/Sibling snapshots).
    *   **Issue 1.1.2: Implement Schema Validation Logic**
        *   *Subtasks:* Create JSON Schema definition; Implement validation middleware in the SDK.

---

### **Epic 2: Context-Aware Recording Engine**
**Description:** The recorder must capture "Intent." When a user clicks, the engine captures the target element plus its surroundings (The "Context") to build a resilient anchor.

#### **Epic Architecture (Sequence Diagram)**
```mermaid
sequenceDiagram
    participant U as User
    participant I as Interceptor
    participant C as ContextManager
    participant S as Storage
    U->>I: Click/Input Action
    I->>C: Capture Target + 3-Level Hierarchy
    C->>C: Generate Weighted Fingerprint
    C->>S: Save Universal Action Event
```

*   **User Story 2.1:** As a user, I want the recorder to group rapid interactions (like typing) into single intent-based actions.
    *   **User Story Diagram (Debounce Logic):**
    ```mermaid
    stateDiagram-v2
        [*] --> Listening
        Listening --> Buffering: KeyDown Event
        Buffering --> Buffering: New KeyStroke < 500ms
        Buffering --> Finalizing: Idle > 500ms
        Finalizing --> Listening: Commit to UEO
    ```
    *   **Issue 2.1.1: Implement Global Event Interceptor**
        *   *Subtasks:* Create low-level hooks for Mouse/Keyboard; Filter out system-level noise events.
    *   **Issue 2.1.2: Contextual Snapshot Module**
        *   *Subtasks:* Implement "Sibling-Tree" capture; Store computed CSS/styles for visual matching.

---

### **Epic 3: Resilient Self-Healing Playback Engine**
**Description:** The "Brain" of the system. If a selector fails (e.g., an ID changed), the engine uses fuzzy logic and heuristics to find the most likely candidate.

#### **Epic Architecture (Decision Flow)**
```mermaid
flowchart TD
    Start[Execute Step] --> Search[Find by Primary ID]
    Search --> Found{Found?}
    Found -- Yes --> Exec[Perform Action]
    Found -- No --> Healing[Trigger Self-Healing]
    Healing --> Heuristics[Scan Multi-Heuristics]
    Heuristics --> Scoring[Calculate Confidence Scores]
    Scoring --> Threshold{Score > 0.8?}
    Threshold -- Yes --> Exec
    Threshold -- No --> Fail[Throw ElementNotFound]
```

*   **User Story 3.1:** As an automation engine, I want to use a weighted scoring system to identify moved elements.
    *   **User Story Diagram (Scoring Logic):**
    ```mermaid
    graph TD
        A[Candidate Element] --> B[Text Match: 40%]
        A --> C[Location Match: 20%]
        A --> D[Role/Type Match: 40%]
        B & C & D --> E{Sum Score}
        E -->|Total > 0.8| F[Target Confirmed]
    ```
    *   **Issue 3.1.1: Weighted Matching Algorithm**
        *   *Subtasks:* Implement Levenshtein distance for text comparison; Implement proximity-based coordinate checking.
    *   **Issue 3.1.2: Smart-Wait/Polling Service**
        *   *Subtasks:* Build async retry loop; Implement "DOM-Settled" detection (wait for animations to stop).

---

### **Epic 4: Multi-Platform Element Adapters**
**Description:** Provides the translation layer between specific UI frameworks (Web, Windows, Electron) and the Universal Element Object.

#### **Epic Architecture (Bridge Pattern)**
```mermaid
graph TD
    Core[SDK Playback Core] --> Adapter[Universal Adapter Interface]
    Adapter --> Web[Web DOM Adapter]
    Adapter --> Win[Windows UIAutomation Adapter]
    Adapter --> Mobile[Appium/Mobile Adapter]
```

*   **User Story 4.1:** As a developer, I want to record on a Web Browser and play back on an Electron desktop app.
    *   **User Story Diagram (Translation Flow):**
    ```mermaid
    graph LR
        DOM[Web DOM Node] --> WebAdap[Web Adapter]
        WebAdap --> UEO[Universal Object]
        UEO --> WinAdap[Windows Adapter]
        WinAdap --> UIAuto[UIAutomation Element]
    ```
    *   **Issue 4.1.1: Web DOM to UEO Mapper**
        *   *Subtasks:* Handle Shadow-DOM traversal; Map ARIA roles to Universal Roles.
    *   **Issue 4.1.2: Windows Accessibility Bridge**
        *   *Subtasks:* Integrate with Microsoft UIAutomation libraries; Map "AutomationID" to "PrimaryID".

---

### **Epic 5: Management & Optimization Tooling**
**Description:** Visibility into the "Self-Healing" process. Allows users to see what was healed and "promote" the new selectors to the main script.

#### **Epic Architecture (Data Feedback Loop)**
```mermaid
sequenceDiagram
    participant E as Engine
    participant L as Healing Log
    participant D as Dashboard
    participant P as Script Project
    E->>L: Log "Healed Element X using Text Match"
    L->>D: Display "Healing Suggestion"
    D->>P: User approves: Update original script
```

*   **User Story 5.1:** As a developer, I want a visual overlay to see which element the SDK is currently targeting during playback.
    *   **Issue 5.1.1: Debugger Overlay Implementation**
        *   *Subtasks:* Create a Canvas-based "Highlight" box; Display "Confidence Score" tooltip next to elements.
    *   **Issue 5.1.2: Healing Report CLI**
        *   *Subtasks:* Export a diff of "Original Selector vs. Healed Selector"; Implement auto-update command for script files.