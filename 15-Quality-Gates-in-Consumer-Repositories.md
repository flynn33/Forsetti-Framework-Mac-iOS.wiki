## 15. Quality Gates in Consumer Repositories

Every app using Forsetti should enforce:

- architecture policy tests (dependency/import rules).
- strict lint rules for modular/OOP constraints.
- CI blocking merges unless tests + lint pass.

### 15.1 Example Verify Script

```bash
#!/usr/bin/env bash
set -euo pipefail

swift test --parallel --enable-code-coverage
swiftlint lint --strict --config .swiftlint.yml
```

### 15.2 Example GitHub Actions Workflow

```yaml
name: Forsetti Guardrails

on:
  pull_request:
  push:

jobs:
  enforce:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v4
      - run: brew install swiftlint
      - run: ./Scripts/verify-forsetti-guardrails.sh
```
