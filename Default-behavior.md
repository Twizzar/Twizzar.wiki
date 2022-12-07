# Default behavior


# Override the Default behavior

```mermaid
flowchart LR;
    cb(Custom Builder) -- overrides --> sd(System Default);
    ut(Unit Test) -- overrides --> cb;
```