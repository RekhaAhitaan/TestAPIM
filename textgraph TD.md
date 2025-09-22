textgraph TD
    subgraph "Consumer Layer (G2B/G2C/G2G)"
        ExternalConsumer[Externe Consumer<br>e.g., Burgers via JuBES]
        InternalConsumer[Interne Consumer<br>e.g., Ketenpartners JenV]
    end

    subgraph "Data Model Entities"
        API[API<br>- Name<br>- Version<br>- Context<br>- Status<br>- Type (REST/ebMS)]
        Resource[Resource<br>- Method (GET/POST)<br>- Path<br>- Auth Type (OAuth/mTLS)]
        Application[Application<br>- Name<br>- Owner<br>- Tier (1000 TPS)]
        Subscription[Subscription<br>- Status<br>- Tier ID]
        User[User<br>- ID (Anonymized)<br>- Role (Developer/Admin)]
        Event[Event<br>- Type (Request/Lifecycle)<br>- Timestamp]
        Log[Log<br>- Timestamp<br>- Status Code<br>- User ID (Anonymized)]
    end

    subgraph "Business Processes"
        Lifecycle[API Lifecycle Management<br>(Create/Publish/Deprecate)]
        Onboarding[Consumer Onboarding<br>(Subscribe/Unsubscribe)]
        RequestProcessing[API Request Processing<br>(Auth/Route/Mediate)]
        ebMSIntegration[ebMS Integration<br>(Async Transformation)]
        Monitoring[Monitoring & Compliance<br>(Usage/Analytics)]
    end

    subgraph "Enrichment & Backend"
        Enrichment[Verrijkingslaag<br>B2B/OSB/Axway/BPEL<br>ebMS Handling]
        Backend[Backend Services<br>IND Databases/Systemen]
    end

    %% Data Model Relationships
    API --> Resource
    API <--> Application : via Subscription
    User --> API
    User --> Application
    API --> Event
    API --> Log

    %% Business Process Flows
    ExternalConsumer -->|API Calls| RequestProcessing
    InternalConsumer -->|API Calls| RequestProcessing
    RequestProcessing --> Gateway[API Gateway]
    Gateway --> Enrichment
    Enrichment --> Backend

    Lifecycle --> API
    Onboarding --> Subscription
    ebMSIntegration --> Event
    Monitoring --> Log

    classDef entity fill:#e1f5fe,stroke:#01579b,stroke-width:2px
    classDef process fill:#f3e5f5,stroke:#4a148c,stroke-width:2px
    classDef layer fill:#e8f5e8,stroke:#1b5e20,stroke-width:2px

    class API,Resource,Application,Subscription,User,Event,Log entity
    class Lifecycle,Onboarding,RequestProcessing,ebMSIntegration,Monitoring process
    class ExternalConsumer,InternalConsumer,Enrichment,Backend layer
Uitleg van het Diagram