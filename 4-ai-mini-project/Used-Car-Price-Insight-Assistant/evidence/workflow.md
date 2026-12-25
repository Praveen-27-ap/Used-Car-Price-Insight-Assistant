# Solution workflow

```mermaid
flowchart TD
    A[User enters car details] --> B{Validation}
    B -- errors --> C[Show errors]
    B -- valid, with any warnings --> D[ML price estimate and range]
    D --> E[Price factors and rule-based advice]
    E --> F[Final output]
    D -. facts .-> G[Optional AI assistant]
    G --> F
```

The estimate, factors and advice do not use generative AI. The assistant needs a configured provider.
