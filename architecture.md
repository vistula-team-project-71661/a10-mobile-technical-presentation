## Architecture diagrams

Android and iOS each run a build of the shared Flutter workflow. The Flutter repository calls the Java REST service. Java validates the request and uses parameterized SQL to access persisted tasks. The phone retains the current draft.

```mermaid
flowchart LR
   A[Android] --> F[Shared Flutter app]
   I[iOS] --> F
   F -->|HTTPS and JSON| J[Java REST API]
   J -->|Bound SQL| D[(Tasks database)]
```

```mermaid
sequenceDiagram
   participant F as Flutter editor
   participant J as Java REST API
   participant D as SQL database
   F->>J: POST /tasks
   alt Valid title
      J->>D: Bind values and insert row
      D-->>J: Return committed task with id
      J-->>F: 201 Created with saved task
   else Invalid title
      J-->>F: 400 with field error
   end
```
