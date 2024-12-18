# MMRC Architecture

MMRC consists of four main parts. In addition to these main parts, it includes many helper classes to deal with common scenarios, like providing an entity or dealing with locations.

| Component | Description |
|---|---|
|Message Bus|Facilitates the firing and listening of messages, including state changes, service calls, and time updates.|
|State Machine|It manages state transitions and maintains the current state of the system. Additionally sends stateChanged messages when a state has been changed. Additionally, |
|Service Registry| It provides a centralized registry for services, enabling other components to discover and invoke these services. Listens on the message bus for callService messages and allows other code to register service actions.|
|Timer|Sends a timeChanged message periodically on the message bus.|

```mermaid
graph TD
    subgraph EN["Domains"]
        subgraph "Hardware Domain"
            SE["Sensor"]
            BS["Binary Sensor"]
        end
        subgraph "Signals Domain"
            SI["Signal"]
            SSM["Signal Mast"]
        end
        subgraph "Track Domain"
            BL["Block"]
            TO["Turnout"]
        end
        subgraph "Trains Domain"
            LO["Locomotive"]
            CA["Car"]
        end
        subgraph "Automation Domain"
            WA["Warrant"]
        end
    end 

    MB["Message Bus"]
    SM["State Machine"]
    SR["Service Registry"]
    TI["Timer"]
    ER["Entity Registry"]

    SM -->|state changed messages| MB
    MB -->|callService\nmessages| SR
    SR -->|serviceCalled\nmessages| MB
    TI -->|periodic ticks| MB
    EN -->|fire messages| MB
    MB -->|call event listeners| EN

    EN -->|register entities| ER
    ER -->|entity register changes| MB
    
    SM -->|set state| EN
```
