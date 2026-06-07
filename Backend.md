## JSONL 
For Manta's source of truth, we use a local append-only JSONL file that stores each user action upon execution. The file is created upon running `mt create`, and appended to with other writing commands. Each line is a self-contained JSON object representing the event:

```jsonl
{"type":"issue.created","timestamp":"2026-06-05T02:22:57.707Z","actor":"name","issueId":"manta-qn23","issue":{"title":"temp","description":"","status":"open","priority":"p5","issueType":"task","assignee":null,"createdAt":"2026-06-05T02:22:57.707Z","createdBy":"name","updatedAt":"2026-06-05T02:22:57.707Z","updatedBy":"name"}}
```

Every event shares the same information:
| Field | Description |
| ----- | ----------- |
| `type` | The kind of event (e.g. `issue.created`) |
| `timestamp` | ISO 8601 UTC timestamp of when the event occurred |
| `actor` | The user who triggered the event |
| `issueID` | The ID of the affected issue |
| `issue` | The issue object itself |

### Why Append-only?
Writing to the log is purely appending. This makes every action run in O(1) regardless of how large the log grows, and keeps the CLI responsive even on large projects. The full history is preserved as a side effect, and makes it easier to replay events in the event of data corruption/loss. 


## SQLite 

doesn't have to be this structure, just explain key files and key ADR concepts. 
Manta uses a SQLite database as a local storage that enables fast querying. Each developer will have their own SQLite database that lives on their computer in the `.manta` directory and the SQLite database will never be pushed to the GitHub repository. Once the JSONL file is pulled and synced, Manta will query all of the data required for each command from the database.