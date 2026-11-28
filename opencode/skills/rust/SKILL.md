---
name: rust
description: A skill about my own rust conventions and best practices.
---

## Best Practices
- Use `cargo fmt` to format code consistently.
- For linting always prefer using `clippy` to catch common mistakes and improve code quality, always fix the warnings and errors it produces.
- Avoid using dyn, instead, prefer using generics when possible.
