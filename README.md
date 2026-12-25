# Tariff Mapper

Reads tariff files, matches their rates to the procedures and rooms in an output file, and fills that file in.

Status: design only. No code yet.

## Workflow

```mermaid
flowchart TD
    A["Tariff files<br/>PDF, images, Excel"] --> C["Read tariff files<br/>All sheets, pages, OCR"]
    C --> D["Standardise rates<br/>One common list"]
    D --> E["Match procedures<br/>Exact, abbreviation, closest"]
    B["Output file<br/>Procedures, rooms"] --> E
    E --> F["Get room rates<br/>Requested, or all rooms"]
    F --> G{"Confident match?<br/>OCR rates need review"}
    G -->|Yes| H["Fill output file<br/>Keep its format"]
    G -->|No| I["Human review<br/>Confirm or correct"]
    I --> H
    H --> J["Completed file, report<br/>Source of every rate"]
```

Original diagram: [docs/workflow.jpeg](docs/workflow.jpeg)
