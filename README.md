# Carbon- and Cost-Aware Scheduling Diagrams

## Architecture Flowchart

```mermaid
flowchart TD
    U[User / Data Scientist] --> API[Job API / CLI]

    subgraph CP[Control Plane - Python]
        API --> S[Carbon-Cost Aware Scheduler Operator]
        S --> D{Decision Engine}
        D --> P[Policy:\nscore = cost + carbon + SLA risk + migration overhead]
    end

    CAPI[ElectricityMap API\nCarbon Intensity] --> S
    PRAPI[Azure Spot Price API\nVM Cost] --> S

    subgraph R1[AKS Cluster - Norway (Green)]
        N1[Spot Node Pool]
        POD1[Running CPU Job Pod]
        A1[CRIU Agent DaemonSet]
        N1 --- POD1
        A1 --- POD1
    end

    subgraph R2[AKS Cluster - Germany (Brown)]
        N2[Spot Node Pool]
        POD2[Restore/Resume Pod]
        A2[CRIU Agent DaemonSet]
        N2 --- POD2
        A2 --- POD2
    end

    BLOB[(Azure Blob Storage\nCheckpoint Artifacts)]
    IMDS[Azure IMDS/Scheduled Events\nSpot Preemption Warning]
    OBS[Prometheus + Grafana\nMetrics/Logs]

    D -->|Initial placement to best region| N1
    POD1 --> OBS
    POD2 --> OBS

    IMDS -->|Preemption event| A1
    A1 -->|Checkpoint + freeze| POD1
    A1 -->|Upload checkpoint| BLOB

    S -->|Recompute target region| D
    D -->|Migrate if benefit > overhead| N2
    BLOB -->|Download checkpoint| POD2
    POD2 -->|Resume job| U
```

## Runtime Sequence

```mermaid
sequenceDiagram
    participant User
    participant API as Job API
    participant Sch as Scheduler Operator
    participant Carbon as Carbon API
    participant Price as Spot Price API
    participant AKS1 as AKS Norway
    participant CRIU as CRIU Agent
    participant Blob as Blob Storage
    participant IMDS as Spot Warning (IMDS)
    participant AKS2 as AKS Germany

    User->>API: Submit container job (+ SLA/deadline)
    API->>Sch: Create scheduling request
    Sch->>Carbon: Fetch carbon intensity
    Sch->>Price: Fetch spot prices
    Sch->>Sch: Compute score per region/node pool
    Sch->>AKS1: Deploy pod in best region

    loop Runtime monitoring
        Sch->>Sch: Track carbon/cost/SLA and migration gain
    end

    IMDS->>CRIU: Preemption warning (~30s)
    CRIU->>CRIU: Checkpoint running container
    CRIU->>Blob: Save checkpoint files
    Sch->>Sch: Select new target region
    Sch->>AKS2: Start restore pod
    AKS2->>Blob: Pull checkpoint
    AKS2->>AKS2: Restore container state
    AKS2-->>User: Job continues/completes
```
