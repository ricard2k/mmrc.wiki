# Entity configuration

Config Entries are configuration data that are persistently stored by MMRC. A config entry is created by a user via the UI. The UI flow is powered by a config flow handler as defined by the component. Config entries can also have an extra options flow handler, also defined by the component.

## Lifecycle

|State|Description|
|---|---|
|not loaded|The config entry has not been loaded. This is the initial state when a config entry is created or when MMRC is restarted."
|loaded|The config entry has been loaded.|
|setup error|An error occurred when trying to set up the config entry.|
|setup retry|A dependency of the config entry was not ready yet. MMRC will automatically retry loading this config entry in the future. Time between attempts will automatically increase.|
|migration error|The config entry had to be migrated to a newer version, but the migration failed.|
|failed unload|The config entry was attempted to be unloaded, but this was either not supported or it raised an exception.|

More information about surfacing errors and requesting a retry are in [Handling Setup Failures](handling_setup_failures.md).

```mermaid
stateDiagram-v2
    [*] --> NotLoaded

    NotLoaded --> Loaded : Load
    Loaded --> NotLoaded : Unload
    NotLoaded --> SetupError : Setup Failed
    SetupError --> NotLoaded : Return
    NotLoaded --> SetupRetry : Retry
    SetupRetry --> NotLoaded : Return
    Loaded --> MigrationError : Migration Failed
    Loaded --> FailedUnload : Unload Failed
```

## Setting up an entry
During startup, MMRC first calls the normal domain setup, and then call the method `setupEntry(entry)` for each entry. If a new Config Entry is created at runtime, MMRC will also call `setupEntry(entry)`.

## Unloading entries
Components can optionally support unloading a config entry. When unloading an entry, the component needs to clean up all entities, unsubscribe any event listener and close all connections. To implement this, add `unloadEntry(entry)` to your Entity.

If you need to clean up resources used by an entity, have the entity implement the `willRemoveFromMMRC` method.

## Removal of entries
If a component needs to clean up code when an entry is removed, it can define a removal method:

``` java
// Handle removal of an entry.
Mono<Void> removeEntry(ConfigEntry config_entry){ }
``` 

## Migrating config entries to a new version
If the config entry version is changed, async_migrate_entry must be implemented to support the migration of old entries. This is documented in detail in the config flow documentation

``` java
// Migrate old entre
Mono<Boolean> migrateEntry(ConfigEntry config_entry){
    Mono.from(true)
}
```

# Modifying a config entry

A `ConfigEntry` object, including the data and options, must never be mutated directly by domains, instead domains must call `updateEntry`, the use of which is illustrated in the config flow documentation.