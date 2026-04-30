- IBM developed
- Natively built-in integration with Instana、Turbonomic、AIOps、Cloud Pak
- lineage from IBM Automation + AIOps

Arch overview
```mermaid
flowchart TD
    subgraph Concert["IBM Concert (AI-driven IT Resilience Platform)"]
        A1[AI Agents<br/>Risk Detection<br/>Resilience Score]
        A2[Unified Insights<br/>SLA / RTO / RPO Modeling]
        A3[Automated Remediation<br/>Patch & Fix Suggestions]
    end

    subgraph Instana["Instana (Observability)"]
        I1[Metrics]
        I2[Traces]
        I3[Service Map]
    end

    subgraph Turbonomic["Turbonomic (Resource Optimization)"]
        T1[Demand Modeling]
        T2[Resource Actions<br/>Resize / Move / Scale]
        T3[Cost Optimization]
    end

    subgraph AIOps["IBM AIOps"]
        AO1[Event Correlation]
        AO2[Root Cause Analysis]
    end

    subgraph CloudPak["Cloud Pak Lineage"]
        CP1[Automation Foundation]
        CP2[Integration Connectors]
    end

    Instana --> Concert
    Turbonomic --> Concert
    AIOps --> Concert
    CloudPak --> Concert

```
Data flow

```mermaid
flowchart LR
    subgraph DataSources["Data Sources"]
        DS1[Instana Telemetry<br/>Metrics/Traces/Dependencies]
        DS2[Turbonomic Resource Models]
        DS3[Infra Logs & Events]
        DS4[CMDB / Topology]
        DS5[Cloud APIs]
    end

    subgraph ConcertCore["Concert Core Engine"]
        CE1[Data Unification Layer]
        CE2[AI Risk Engine<br/>Causal Graph + Pattern Detection]
        CE3[Resilience Scoring<br/>SLA / RTO / RPO]
        CE4[AI Agent Actions<br/>Fix / Patch / Recommend]
    end

    subgraph Outputs["Outputs"]
        O1[Unified Dashboard]
        O2[Risk Heatmap]
        O3[Automated Remediation]
        O4[Compliance & SLA Reports]
    end

    DS1 --> CE1
    DS2 --> CE1
    DS3 --> CE1
    DS4 --> CE1
    DS5 --> CE1

    CE1 --> CE2
    CE2 --> CE3
    CE3 --> CE4

    CE4 --> O1
    CE4 --> O2
    CE4 --> O3
    CE3 --> O4

```


