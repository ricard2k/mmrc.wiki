# Data model
MMRC utilizes a database to log events and parameters for historical tracking. By default, it employs SQLite.

The database file is located in your configuration directory (`<path to config dir>/mmrc.db`).

## Using SQLite

To manually interact with the SQLite database from the command line, you need to have sqlite3 installed. Alternatively, you can use DB Browser for SQLite to view and edit the database. To load your database with sqlite3, use the following command:

```bash
$ sqlite3 home-assistant_v2.db
SQLite version 3.13.0 2016-05-18 10:57:30
Enter ".help" for usage hints.
sqlite>
```

For better readability, set the following options:

```sql
sqlite> .header on
sqlite> .mode column
```

You can also start sqlite3 and attach the database later. Always verify what database are you working with, especially before deleting any data.

```sql
sqlite> .databases
seq  name             file
---  ---------------  ----------------------------------------------------------
0    main             /home/fab/.homeassistant/home-assistant_v2.db
```

# Schema

```mermaid
erDiagram
    MESSAGE_DATA {
        INTEGER data_id PK
        BIGINT hash
        TEXT shared_data
    }

    MESSAGE_TYPES {
        INTEGER message_type_id PK
        VARCHAR(64) message_type
    }

    STATE_ATTRIBUTES {
        INTEGER attributes_id PK
        BIGINT hash
        TEXT shared_attrs
    }

    STATES_META {
        INTEGER metadata_id PK
        VARCHAR(255) entity_id
    }

    MESSAGES {
        INTEGER message_id PK
        CHAR(0) message_type
        CHAR(0) message_data
        CHAR(0) origin
        SMALLINT origin_idx
        CHAR(0) time_fired
        FLOAT time_fired_ts
        CHAR(0) context_id
        CHAR(0) context_user_id
        CHAR(0) context_parent_id
        INTEGER data_id FK
        BLOB context_id_bin
        BLOB context_user_id_bin
        BLOB context_parent_id_bin
        INTEGER message_type_id FK
    }

    STATES {
        INTEGER state_id PK
        CHAR(0) entity_id
        VARCHAR(255) state
        CHAR(0) attributes
        SMALLINT message_id
        CHAR(0) last_changed
        FLOAT last_changed_ts
        FLOAT last_reported_ts
        CHAR(0) last_updated
        FLOAT last_updated_ts
        INTEGER old_state_id FK
        INTEGER attributes_id FK
        CHAR(0) context_id
        CHAR(0) context_user_id
        CHAR(0) context_parent_id
        SMALLINT origin_idx
        BLOB context_id_bin
        BLOB context_user_id_bin
        BLOB context_parent_id_bin
        INTEGER metadata_id FK
    }

    MESSAGE_DATA ||--o{ MESSAGES : has
    MESSAGE_TYPES ||--o{ MESSAGES : describes
    MESSAGES ||--o{ STATES : creates
    STATE_ATTRIBUTES ||--o{ STATES : has
    STATES ||--o{ STATES : "has previous"
    STATES_META ||--o{ STATES : describes
```