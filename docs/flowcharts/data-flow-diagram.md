# Flowchart C: Data Flow & Alert System

```mermaid
flowchart LR
    subgraph INPUTS_ENG ["ENGINEER INPUTS"]
        E1["Part Definitions"]
        E2["Work Orders"]
    end

    subgraph INPUTS_WORKER ["WORKER INPUTS"]
        W1["Prep Time"]
        W2["Execution Time"]
        W3["QC Results"]
        W4["Waste"]
        W5["Tool Wear"]
        W6["Notes"]
    end

    subgraph DB ["DATABASE"]
        D1[("Parts")]
        D2[("Work Orders")]
        D3[("Log Reports")]
        D4[("Alerts")]
    end

    subgraph ENGINE ["PROCESSING"]
        P1["Analytics Engine"]
        P2["Alert Engine"]
        P3["Real-Time Engine"]
    end

    subgraph OUTPUTS ["ADMIN DASHBOARD"]
        O1["Machine Status Grid"]
        O2["Production Reports"]
        O3["Waste & Efficiency"]
        O4["Alert Queue"]
    end

    E1 --> D1
    E2 --> D2
    W1 & W2 & W3 & W4 & W5 & W6 --> D3

    D3 --> P1 & P2 & P3
    D2 --> P3

    P3 --> O1
    P1 --> O2 & O3
    P2 --> O4 & D4
    P2 -->|"Email/In-App"| NOTIFY["Notifications"]
```
