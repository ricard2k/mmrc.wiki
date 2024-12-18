# Domains

```mermaid
 flowchart LR
     DM[Domain]:::lightblue
    EN[Entity]:::lightblue
    CE[Config Entry]:::lightpink
    SR[Service Registry]:::lightgreen
    ER[Entity Registry]:::lightgreen
    MB[Message Bus]:::lightgreen

    DM -->|entities| EN
    EN -->|config| DM
    EN -->|registration| ER
    EN -->|service registration| SR
    EN -->|State change messages| MB
    MB -->|Set state messages| EN
    CE -->|config| EN

    classDef lightblue fill:#ADD8E6;
    classDef lightpink fill:#FFB6C1;
    classDef lightgreen fill:#90EE90;
```

## Configuration

[Configuration](configuration)