Manta uses SQLite and a JSONL file as its storage backend. The SQLite database is local and stays on the users machine (gitignored) , and the JSONL holds the source of truth that gets moved around between team members. 

Manta uses the database for fast-querying, and stores all events in the JSONL file so it can be shared between teammates. The database gets updated on every command from the user or agent. 

## Interface/Pipeline

It all begins with a user or agent inputting a command in their command line.

All valid manta commands begin with our environment variable ```mt``` . After a command is entered, index.js runs a series of try/catches to parse the command, validate it, create the event, and dispatch it to the storage units. If at any point an error is thrown, index catches it and reports the exact error back to the user. Having just one file as our root(index.js) calling the other scripts is a lot less prone to errors than a domino effect of scripts calling one another. Having each pipeline process in its own script makes adding new commands and updating existing commands a lot easier.

## Storage

Store.js is the script that takes the respected event and dispatches it to the database and our JSONL log. Depending on the event received (create, update, delete) , store runs a different api. For all apis, store appends the event to the JSONL file, and makes the necessary change in the SQLite, to keep the users local database up to date. 

## Sync

To allow syncing between users working on the same issue tracker, the only file that needs to be shared is ```.manta/manta.jsonl``` . This file will always append the most recent event to the end, and every time a user enters a command, our program checks to see if the JSONL changed, and if it did it will call our sync api to update your local database. This enables automatic syncing so the user doesn't need to worry about it. The user also has the ability to manually sync with the command ``mt sync`` . For syncing to work properly, it is the users responsibility to correctly share the JSONL file (ie. git) , and communicate with team members on issues. Sync will run down the JSONL log from top to bottom, and update the database accordingly.

![alt](https://github.com/cse110-sp26-group03/cse110-sp26-group03/blob/main/docs/design/storage.png) 