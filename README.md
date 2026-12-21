# sdlc-models-guide

| Model | How it works | Good when | Weak when |
|---|---|---|---|
| Waterfall | Phases in sequence | Requirements are fixed | Requirements change |
| V-model | Each build phase has a test phase | Safety matters | Scope is unclear |
| Iterative | Repeated refinement | The idea is clear, details are not | Budget is fixed tightly |
| Spiral | Loops driven by risk | Large, risky projects | Small projects |
| Agile (Scrum) | Short sprints with feedback | Needs evolve | Users cannot give feedback |

```mermaid
flowchart LR
    P[Plan] --> D[Design] --> B[Build] --> T[Test] --> R[Release] --> F[Feedback] --> P
```
