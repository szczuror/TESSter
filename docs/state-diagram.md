# State Diagram - Investigation

States of one `Investigation`, the object that holds one check of a candidate (UC-01).

```plantuml
@startuml
hide empty description

state "Created" as Created
state "Not checked" as NotChecked
state "Loaded" as Loaded
state "Closed" as Closed

[*] --> Created : TOI number
Created --> NotChecked : [not in catalog\nor catalog unreachable]
Created --> Loaded : load_candidate
Loaded --> Closed : check ends
NotChecked --> [*]
Closed --> [*]
@enduml
```

## Design decisions

| Problem | Alternatives | Decision | Consequence |
|---|---|---|---|
| Which object has the states? | Candidate: only the catalogs change its status. Report: never changes once built. | The investigation, because it changes during a check. | The verdict is not a state but the result of a check. |
| What if the candidate cannot be loaded? | Stop with an error, or build an empty report. | End as *Not checked* with the reason, so the user knows what is missing (FR-02). | When several candidates are checked, the others still get their reports (UC-03). |
