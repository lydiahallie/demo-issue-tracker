---
description: >
  Wrap up a finished issue: set its status to Done, clear the assignee, and
  append a one-line summary of what changed to the description. Trigger on
  phrases like "wrap up X", "I'm done with #N", "close out issue X", "finish
  issue X", "mark X as done".
---

The user wants to wrap up an issue. Their words: $ARGUMENTS

1. GET http://localhost:3000/api/issues — list all issues.
2. Identify the target issue from $ARGUMENTS (match by title keywords or numeric
   id).
3. Compose a concise one-line summary of what was accomplished (draw on
   conversation context).
4. PATCH http://localhost:3000/api/issues/<id> with:
   `{ "status": "done", "description": "<existing description>\n\nSummary: <one-line summary>" }`
5. Confirm to the user that the issue is closed and show the summary you wrote.
