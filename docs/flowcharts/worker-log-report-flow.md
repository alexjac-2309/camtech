# Flowchart B: Detailed Worker Log Report Process

```mermaid
flowchart TB
    ENTRY([Worker selects part]) --> INIT

    subgraph INIT_BLOCK ["AUTO-POPULATE"]
        INIT["Open Log Report Form"] --> AUTO["SYSTEM: Auto-fill fields"]
        AUTO --> F1["Part Number"]
        AUTO --> F2["Date"]
        AUTO --> F3["Drawing Number"]
        AUTO --> F4["Load part drawing"]
    end

    F1 & F2 & F3 & F4 --> READY["<b>UI-010: Log Report Form</b><br/>Ready for worker input"]

    READY --> STEP1

    subgraph STEP1_BLOCK ["STEP 1: MACHINE PREP"]
        STEP1["Worker preps machine"] --> TIMER_Q{Use timer?}
        TIMER_Q -- Yes --> START_T["Tap START"] --> DO_PREP["Setup tooling,<br/>fixtures, material"] --> STOP_T["Tap STOP<br/>Time auto-recorded"]
        TIMER_Q -- No --> MANUAL["Enter minutes manually"]
    end

    STOP_T & MANUAL --> PREP_DONE["Machine Prep Time saved"]

    PREP_DONE --> STEP2

    subgraph STEP2_BLOCK ["STEP 2: PRODUCTION"]
        STEP2["Tap START PRODUCTION"] --> STATUS_UPDATE["SYSTEM: Machine status Active"]
        STATUS_UPDATE --> RUNNING["CNC running..."]
        RUNNING --> ISSUE{Issue?}
        ISSUE -- No --> STOP_PROD["Tap STOP PRODUCTION"]
        ISSUE -- Yes --> PAUSE["Tap PAUSE + add note"]
        PAUSE --> RESUME{Resume?}
        RESUME -- Yes --> RUNNING
        RESUME -- No --> STOP_PROD
    end

    STOP_PROD --> EXEC_DONE["Real Execution Time saved"]

    EXEC_DONE --> DEVIATION{Deviation from<br/>planned time > 20%?}
    DEVIATION -- Yes --> WARNING["Warning shown"]
    DEVIATION -- No --> STEP3
    WARNING --> STEP3

    subgraph STEP3_BLOCK ["STEP 3: QUALITY CONTROL"]
        STEP3["Inspect produced part"] --> QC{Pass?}
        QC -- Pass --> QC_PASS["Mark PASS"]
        QC -- Fail --> QC_FAIL["Mark FAIL + reason"]
    end

    QC_PASS & QC_FAIL --> QC_DONE["Control Done By saved"]

    QC_DONE --> STEP4["STEP 4: Record Waste<br/>Use +/- stepper buttons"]
    STEP4 --> WASTE_DONE["Waste saved"]

    WASTE_DONE --> STEP5["STEP 5: Tool Wear<br/>Select: Good / Worn / Replace"]
    STEP5 --> TOOL_DONE["Tool Wear saved"]

    TOOL_DONE --> STEP6["STEP 6: Notes<br/>Free text (optional)"]
    STEP6 --> NOTES_DONE["Notes saved"]

    NOTES_DONE --> REVIEW["<b>UI-011: Review Summary</b><br/>All fields displayed"]
    REVIEW --> CONFIRM{Correct?}
    CONFIRM -- No --> EDIT["Edit field"] --> REVIEW
    CONFIRM -- Yes --> SUBMIT["Tap SUBMIT"]
    SUBMIT --> DB[("Save to database")]
    DB --> CHECKS["SYSTEM: Check thresholds"]
    CHECKS --> DONE["<b>Success Screen</b><br/>Log submitted"]
```
