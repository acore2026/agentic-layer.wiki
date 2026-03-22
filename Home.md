Welcome to the agentic-layer wiki!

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