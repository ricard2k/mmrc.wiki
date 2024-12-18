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

![alt text](image.png)