# 逻辑视图
```mermaid
graph TD
    %% Styling
    classDef external fill:#fce4ec,stroke:#c2185b,stroke-width:2px;
    classDef a2ui fill:#e8eaf6,stroke:#3f51b5,stroke-width:2px;
    classDef ai fill:#e3f2fd,stroke:#1565c0,stroke-width:2px;
    classDef core fill:#fff8e1,stroke:#fbc02d,stroke-width:2px;

    %% External Apps
    subgraph "External Channels"
        TG["Telegram"]:::external
        FS["Feishu"]:::external
        WA["WhatsApp"]:::external
        SMS:::external
    end

    %% A2UI Layer
    subgraph "A2UI Layer (New)"
        OmniGW["<b>Omnichannel Gateway (A2UI)</b><br/>Webhook Receiver & Normalizer"]:::a2ui
    end

    %% Agentic Core
    subgraph "6G Agentic Core (Go MVP)"
        AAIHF["<b>AAIHF</b><br/>(adk-go Reasoner)"]:::ai
        ACRF["<b>ACRF</b><br/>(Skill Registry)"]:::ai
        IGW["<b>A-IGW</b><br/>(Fleet Translator)"]:::ai
    end

    %% Legacy Core
    subgraph "Legacy 5G Core"
        F5GC["<b>free5gc NFs</b><br/>(AMF, SMF, NEF)"]:::core
    end

    %% Connections
    TG & FS & WA & SMS -- "Platform-specific Webhooks" --> OmniGW
    OmniGW -- "Normalized JSON Intent" --> AAIHF
    AAIHF -- "1. SearchSkill()" --> ACRF
    AAIHF -- "2. ExecuteSkill()" --> IGW
    IGW -- "3. 3GPP OpenAPI Calls" --> F5GC
    
    %% Return Path
    IGW -. "Status" .-> AAIHF
    AAIHF -. "Final LLM Response" .-> OmniGW
    OmniGW -. "Formatted Chat Message" .-> TG
```

# 第一阶段实现设计
```mermaid
sequenceDiagram
    autonumber
    
    box rgb(252, 228, 236) "External"
    actor User as Telegram / Feishu App
    end

    box rgb(232, 234, 246) "A2UI Layer"
    participant OmniGW as Omnichannel Gateway
    end

    box rgb(227, 242, 253) "6G Agentic Core [Go MVP]"
    participant AAIHF as AAIHF (adk-go Reasoner)
    participant ACRF as ACRF (Skill Registry)
    participant IGW as A-IGW (Translator)
    end
    
    box rgb(255, 248, 225) "Legacy 5G Core [free5gc]"
    participant AMF as AMF
    participant SMF as SMF
    participant NEF as NEF
    end

    %% Stage 1: Intent
    Note over User, AAIHF: Stage 1: Intent (The "Why")
    User->>OmniGW: Chat: "Wake up fleet for firmware update"
    OmniGW->>AAIHF: POST /intent {prompt, user_id}
    Note over AAIHF: LLM processes natural language<br/>Determines required capability
    
    %% Stage 2: Skill
    Note over AAIHF, ACRF: Stage 2: Skill (The "Interface")
    AAIHF->>ACRF: SearchSkill("mcp://skill/device/fleet-update")
    ACRF-->>AAIHF: Return Profile (AgenticService-URI: http://igw:8081/invoke)
    
    %% Stage 3: Service Directive
    Note over AAIHF, NEF: Stage 3: Service Directive (The "How")
    AAIHF->>IGW: ExecuteSkill (POST /invoke)
    
    Note over IGW: A-IGW acts as Universal Translator<br/>Maps 1 Skill to 3 Core APIs
    
    IGW->>AMF: 1. Namf_MT_EnableUEReachability
    AMF-->>IGW: 200 OK
    
    IGW->>SMF: 2. Nsmf_PDUSession_UpdateSMContext
    SMF-->>IGW: 200 OK
    
    IGW->>NEF: 3. Nnef_AFSessionWithQoS_Create
    NEF-->>IGW: 201 Created
    
    %% Return Path
    Note over IGW, User: Confirmation & Feedback
    IGW-->>AAIHF: Success (Translation Sequence Completed)
    Note over AAIHF: LLM generates human-friendly summary
    AAIHF-->>OmniGW: {response: "Fleet successfully woken up..."}
    OmniGW-->>User: Chat: "Fleet successfully woken up and QoS provisioned."
```

# 下一阶段实现设计
```mermaid
sequenceDiagram
    autonumber
    
    box rgb(227, 242, 253) "6G Agentic Layer"
    participant AAIHF as AAIHF (Core Reasoner)
    participant ACRF as ACRF (Semantic Matching Engine)
    participant VDB as Vector Database (Inside ACRF)
    participant IGW as A-IGW (Target Node)
    end

    Note over AAIHF: LLM deduces an abstract goal<br/>from the user's raw prompt
    
    AAIHF->>ACRF: Nacrf_SkillDiscovery_Request<br/>(required-skill: "ensure-device-reachability")
    
    Note over ACRF: Step 1: Vector Conversion<br/>Translates text intent into a<br/>high-dimensional math vector
    
    ACRF->>VDB: Query: [0.12, -0.88, 0.45, ...]
    
    Note over VDB: Step 2: Similarity Search<br/>Calculates distance between the query<br/>and all registered network skills
    
    VDB-->>ACRF: Best Match: "mcp://skill/device/fleet-update"
    
    Note over ACRF: Step 3: Confidence Check<br/>Similarity Score = 0.94<br/>(Exceeds 0.85 Confidence Threshold)
    
    ACRF-->>AAIHF: Nacrf_SkillDiscovery_Response<br/>(AgenticService-URI: http://igw:8081/invoke)
    
    Note over AAIHF, IGW: The LLM now knows exactly WHERE to send the command
    AAIHF->>IGW: ExecuteSkill (POST /invoke)
    
    Note over IGW: Gateway executes 3GPP signaling...
```