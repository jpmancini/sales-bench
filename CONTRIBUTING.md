# Contributing

sales-bench is a scope under review. Useful contributions now:

- **Issues** on the design: a task family that measures the wrong thing, a metric that can be gamed, a
  leakage path, a protocol field an adapter can't fill.
- **Pull requests** to docs, schemas or the fictional example. Keep docs concise; tables over prose.

Rules:

1. **No real data, ever**: no real people, companies, figures, email addresses, quotes or call text, in
   files, issues or PR descriptions. Use invented names, `.example` domains and `example.invalid` URLs.
2. **Never post pack content** (scenarios, rubrics, pattern cards, outcome records) from a sealed pack,
   even "anonymized". Report a suspected leak privately to the maintainer.
3. Keep the spec **SUT-agnostic**: describe inputs and outputs, not a particular product's internals.
4. Keep the protocol compatible with FDE-bench's SUT protocol where it overlaps (docs/protocol.md).
5. Validate JSON against `schemas/` before opening a PR.

By contributing you agree your contribution is licensed under the MIT License (LICENSE).
