# Domains

```mermaid
  flowchart LR
     DM[Domain]:::pastelblue
    EN[Entity]:::pastelblue
    CE[Config Entry]:::pastelpink
    SR[Service Registry]:::pastelgreen
    ER[Entity Registry]:::pastelgreen
    MB[Message Bus]:::pastelgreen

    DM -->|entities| EN
    EN -->|config| DM
    EN -->|registration| ER
    EN -->|service registration| SR
    EN -->|State change messages| MB
    MB -->|Set state messages| EN
    CE -->|config| EN

    classDef pastelblue fill:#AFCBFF,color:#000;
    classDef pastelpink fill:#FFB3BA,color:#000;
    classDef pastelgreen fill:#B9E8C9,color:#000;
```

## Configuration

[Configuration](configuration)