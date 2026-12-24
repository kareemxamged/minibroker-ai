# The road of a voice note

```mermaid
flowchart TD
    A[Broker sends a voice note] --> B[Speech becomes text]
    B --> C[AI picks out the client, budget, area and next step]
    C -->|provider fails| D[Second provider]
    D -->|also down| E[Plain rules]
    C --> F{Does it fit the form?}
    D --> F
    E --> F
    F -->|yes| G[Client card saved]
    F -->|something is off| H[That field is corrected or left empty]
    H --> G
    G --> I[Card goes back to the broker]
    G --> J[Nine in the morning: follow-ups of the day]
```

An empty field is better than an invented one. The broker can fill it with another voice note.
