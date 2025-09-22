# UDAN Recording and Playback Architecture Diagram

This diagram shows the complete architecture for the recording and playback functionality in the UDAN system, including all dependencies and data flows.

```mermaid
graph TB
    %% User Interface Layer
    UI[User Interface]
    
    %% Main Recording Flow
    subgraph "Recording Flow"
        direction TB
        UserClick[User Click Event] 
        RecordUserClick[recordUserClick.ts]
        ClickValidation{Click Validation}
        MetaProcessing[Metadata Processing]
        SaveClick[saveClickData]
        RecordService[recordService.ts]
        StorageUpdate[Update Storage]
    end
    
    %% Main Playback Flow  
    subgraph "Playback Flow"
        direction TB
        PlayTrigger[Play Trigger]
        GetRecord[getSelectedRecordFromStore]
        InvokeNode[invokeNode.ts]
        MatchNode[matchNode]
        SearchElements[Element Search & Match]
        ExecuteAction[matchAction]
        UpdateStatus[updateRecordToStore]
        PlayNext[playNextNode]
    end
    
    %% Storage Layer
    subgraph "Storage Layer"
        LocalStorage[(Local Storage)]
        SessionStorage[(Session Storage)]
        RecordingSequence[Recording Sequence]
        SelectedRecording[Selected Recording]
    end
    
    %% Core Utilities
    subgraph "Core Utilities (index.ts)"
        SetToStore[setToStore]
        GetFromStore[getFromStore]
        GetAbsoluteOffsets[getAbsoluteOffsets]
        ClickableElementExists[clickableElementExists]
        CompareNodes[compareNodes]
        GetObjData[getObjData]
    end
    
    %% Recording Utilities
    subgraph "Recording Utilities"
        GetClickedInputLabels[getClickedInputLabels]
        CheckNodeValues[checkNodeValues]
        MapElementToForm[mapClickedElementToHtmlFormElement]
        ProcessNode[processNodeForClickData]
    end
    
    %% Playback Utilities
    subgraph "Playback Utilities"
        ProcessDistance[processDistanceOfNodes]
        SearchNodes[searchNodes]
        RemoveToolTip[removeToolTip]
        AddToolTip[addToolTip]
        Delay[delay]
    end
    
    %% External Services
    subgraph "External Services"
        REST[REST API]
        UserService[userService]
        Translation[translation]
        Events[events]
        Notifications[addNotification]
    end
    
    %% Configuration
    subgraph "Configuration"
        Config[CONFIG]
        GlobalConfig[UDAGlobalConfig]
        Endpoints[ENDPOINT]
    end
    
    %% Error Handling
    subgraph "Error Handling & Logging"
        ConsoleLogger[UDAConsoleLogger]
        ErrorLogger[UDAErrorLogger]
    end
    
    %% Main Flow Connections
    UI --> UserClick
    UserClick --> RecordUserClick
    RecordUserClick --> ClickValidation
    
    %% Recording Flow Details
    ClickValidation -->|Valid| MetaProcessing
    ClickValidation -->|Invalid| RecordUserClick
    MetaProcessing --> SaveClick
    SaveClick --> RecordService
    RecordService --> StorageUpdate
    
    %% Playback Flow Details
    UI --> PlayTrigger
    PlayTrigger --> GetRecord
    GetRecord --> InvokeNode
    InvokeNode --> MatchNode
    MatchNode --> SearchElements
    SearchElements -->|Found| ExecuteAction
    SearchElements -->|Not Found| Notifications
    ExecuteAction --> UpdateStatus
    UpdateStatus --> PlayNext
    PlayNext --> InvokeNode
    
    %% Storage Connections
    StorageUpdate --> LocalStorage
    StorageUpdate --> RecordingSequence
    GetRecord --> SelectedRecording
    SelectedRecording --> LocalStorage
    RecordingSequence --> LocalStorage
    
    %% Utility Dependencies - Recording
    RecordUserClick --> GetClickedInputLabels
    RecordUserClick --> CheckNodeValues
    RecordUserClick --> MapElementToForm
    RecordUserClick --> ClickableElementExists
    RecordUserClick --> SetToStore
    RecordUserClick --> GetFromStore
    SaveClick --> ProcessNode
    
    %% Utility Dependencies - Playback
    InvokeNode --> GetFromStore
    InvokeNode --> SetToStore
    InvokeNode --> GetObjData
    MatchNode --> GetAbsoluteOffsets
    MatchNode --> ProcessDistance
    MatchNode --> SearchNodes
    ExecuteAction --> RemoveToolTip
    ExecuteAction --> Delay
    
    %% External Service Dependencies
    RecordUserClick --> Translation
    RecordUserClick --> Notifications
    RecordService --> REST
    RecordService --> UserService
    InvokeNode --> Events
    InvokeNode --> Translation
    InvokeNode --> Notifications
    
    %% Configuration Dependencies
    RecordUserClick --> Config
    RecordUserClick --> GlobalConfig
    InvokeNode --> Config
    RecordService --> Endpoints
    
    %% Error Handling Dependencies
    RecordUserClick --> ErrorLogger
    InvokeNode --> ConsoleLogger
    RecordService --> ConsoleLogger
    RecordService --> ErrorLogger
    
    %% Data Flow Annotations
    UserClick -.->|"DOM Event"| RecordUserClick
    RecordService -.->|"API Calls"| REST
    LocalStorage -.->|"Persistence"| RecordingSequence
    LocalStorage -.->|"Persistence"| SelectedRecording
    
    %% Styling
    classDef recordingFlow fill:#e1f5fe
    classDef playbackFlow fill:#f3e5f5
    classDef storage fill:#fff3e0
    classDef utilities fill:#e8f5e8
    classDef external fill:#fff8e1
    classDef config fill:#fce4ec
    classDef error fill:#ffebee
    
    class RecordUserClick,ClickValidation,MetaProcessing,SaveClick,RecordService,StorageUpdate recordingFlow
    class PlayTrigger,GetRecord,InvokeNode,MatchNode,SearchElements,ExecuteAction,UpdateStatus,PlayNext playbackFlow
    class LocalStorage,SessionStorage,RecordingSequence,SelectedRecording storage
    class SetToStore,GetFromStore,GetAbsoluteOffsets,ClickableElementExists,CompareNodes,GetObjData utilities
    class REST,UserService,Translation,Events,Notifications external
    class Config,GlobalConfig,Endpoints config
    class ConsoleLogger,ErrorLogger error
```

## Architecture Overview

### Recording Flow
1. **User Interaction**: User clicks on DOM elements
2. **Event Capture**: `recordUserClick.ts` captures and validates clicks
3. **Processing**: Metadata extraction, node validation, and text processing
4. **Storage**: Data saved via `recordService.ts` and stored locally
5. **Sequence Building**: Clicks added to recording sequence

### Playback Flow
1. **Initialization**: Selected recording retrieved from storage
2. **Node Matching**: `invokeNode.ts` matches recorded nodes with current DOM
3. **Element Search**: Multiple strategies for finding matching elements
4. **Action Execution**: Simulated clicks and interactions
5. **Progress Tracking**: Status updates and sequence continuation

### Key Components

#### Recording Components
- **recordUserClick.ts**: Main recording orchestrator
- **recordService.ts**: API integration and data persistence
- **Recording Utilities**: Node processing, validation, and metadata extraction

#### Playback Components
- **invokeNode.ts**: Main playback orchestrator
- **Playback Utilities**: Element matching, distance calculation, and DOM searching
- **Action Execution**: Click simulation and event triggering

#### Shared Infrastructure
- **Storage Layer**: Local storage for sequences and configurations
- **Core Utilities**: DOM manipulation, storage operations, and node comparison
- **External Services**: REST API, user management, and notifications
- **Configuration**: Application settings and global configurations
- **Error Handling**: Logging and error reporting

### Data Flow
- Recording captures user interactions and stores them as structured data
- Playback retrieves stored sequences and attempts to replay actions
- Both flows share common utilities for DOM manipulation and storage
- External services provide API integration and user feedback

This architecture allows for robust recording and playback of user interactions while maintaining separation of concerns and reusable components.