# Flowchart A: Main Process — All Three Roles

```mermaid
flowchart TB
    START([System Entry]) --> LOGIN_SCREEN["<b>UI-001: Login Screen</b><br/>User enters credentials"]
    LOGIN_SCREEN --> AUTH{Valid credentials?}
    AUTH -- No --> LOGIN_ERROR["Show error"]
    LOGIN_ERROR --> LOGIN_SCREEN
    AUTH -- Yes --> ROLE_CHECK{User Role?}

    %% ========== ENGINEER FLOW ==========
    ROLE_CHECK -- Engineer --> ENG_DASH["<b>UI-003: Engineer Dashboard</b>"]

    subgraph ENGINEER ["ENGINEER FLOW"]
        direction TB
        ENG_DASH --> ENG_ACTION{Action?}

        ENG_ACTION -- Manage Parts --> PART_LIST["<b>UI-004: Part List</b>"]
        PART_LIST --> PART_FORM["<b>UI-005: Part Form</b><br/>Part #, drawing #, upload drawing,<br/>planned execution time"]
        PART_FORM --> PART_SAVE[("Save Part Definition")]
        PART_SAVE --> ENG_DASH

        ENG_ACTION -- Assign Work --> MACHINE_LIST["<b>UI-006: Machine List</b><br/>12 CNC machines with status"]
        MACHINE_LIST --> ASSIGN_FORM["<b>UI-007: Work Order Form</b><br/>Select part, set quantity/priority"]
        ASSIGN_FORM --> CREATE_WO[("Create Work Order")]
        CREATE_WO --> AUTO_LOG["SYSTEM: Auto-generate<br/>Log Report template"]
        AUTO_LOG --> ENG_DASH

        ENG_ACTION -- View Reports --> ENG_REPORTS["<b>UI-008: Engineer Reports</b>"]
        ENG_REPORTS --> ENG_DASH
    end

    %% ========== WORKER FLOW ==========
    ROLE_CHECK -- Worker --> WORKER_PIN["<b>UI-002: Tablet Login</b><br/>PIN pad + badge scan"]

    subgraph WORKER ["WORKER / OPERATOR FLOW"]
        direction TB
        WORKER_PIN --> WORKER_AUTH{Valid PIN?}
        WORKER_AUTH -- No --> PIN_ERROR["Show error"]
        PIN_ERROR --> WORKER_PIN
        WORKER_AUTH -- Yes --> MACHINE_ID["SYSTEM: Identify machine<br/>by tablet"]
        MACHINE_ID --> PARTS_LIST["<b>UI-009: Assigned Parts</b><br/>Work queue for this machine"]
        PARTS_LIST --> SELECT_PART["Worker selects part"]
        SELECT_PART --> LOG_FORM["<b>UI-010: Log Report Form</b><br/>Auto-filled: part #, date, drawing #<br/>Drawing visible on screen"]
        LOG_FORM --> FILL["Worker fills mandatory fields<br/>(see Flowchart B for detail)"]
        FILL --> VALIDATE{All fields complete?}
        VALIDATE -- No --> LOG_FORM
        VALIDATE -- Yes --> SAVE_LOG[("Save Log Report")]
        SAVE_LOG --> THRESHOLD{Waste/Tool wear<br/>exceeds threshold?}
        THRESHOLD -- Yes --> ALERT["SYSTEM: Alert Engineer + Admin"]
        THRESHOLD -- No --> COMPLETE["<b>UI-011: Success</b>"]
        ALERT --> COMPLETE
        COMPLETE --> NEXT{Next action?}
        NEXT -- Next part --> PARTS_LIST
        NEXT -- Logout --> LOGOUT_W([Logged Out])
    end

    %% ========== ADMIN FLOW ==========
    ROLE_CHECK -- Admin/CEO --> ADMIN_DASH["<b>UI-012: Admin Dashboard</b><br/>Real-time machine overview"]

    subgraph ADMIN ["ADMIN / CEO FLOW"]
        direction TB
        ADMIN_DASH --> ADMIN_ACTION{Action?}

        ADMIN_ACTION -- Machine Status --> REALTIME["<b>UI-013: Live Machine Grid</b><br/>12 machines, active/idle status"]
        REALTIME --> ADMIN_DASH

        ADMIN_ACTION -- Reports --> REPORTS["<b>UI-014: Reports & Analytics</b><br/>Production, waste, efficiency"]
        REPORTS --> ADMIN_DASH

        ADMIN_ACTION -- Alerts --> ALERT_LIST["<b>UI-015: Alert Queue</b><br/>High waste, tool replacement"]
        ALERT_LIST --> ADMIN_DASH

        ADMIN_ACTION -- Manage --> MANAGE["<b>UI-016: User/Machine Mgmt</b>"]
        MANAGE --> ADMIN_DASH
    end

    %% ========== CROSS-ROLE DATA FLOW ==========
    AUTO_LOG -.->|"Log template appears<br/>in worker queue"| PARTS_LIST
    SAVE_LOG -.->|"Real-time updates<br/>feed dashboard"| ADMIN_DASH
    ALERT -.->|"Alerts appear in<br/>admin queue"| ALERT_LIST
```
