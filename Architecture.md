Manta uses SQLite and a JSONL file as its storage backend. The SQLite database is local and stays on the users machine (gitignored) , and the JSONL holds the source of truth that gets moved around between team members. 

Manta uses the database for fast-querying, and stores all events in the JSONL file so it can be shared between teammates. The database gets updated on every command from the user or agent. 

to be continued...

![alt](https://github.com/cse110-sp26-group03/cse110-sp26-group03/blob/main/docs/design/storage.png) 