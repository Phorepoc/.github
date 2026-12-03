# Contributing to Phorepoc

Fixes and improvements are welcome from anyone, including projects that build on Phorepoc.

- **Where:** a pull request against the repository the change belongs to (`core`, `pdk`, an `adaptation-*` board, a
  feature layer). If unsure, ask first in [Discussions](https://github.com/orgs/Phorepoc/discussions).
- **One topic per pull request**, small enough to review.
- **Commit messages** follow [Conventional Commits](https://www.conventionalcommits.org/) (`fix(scope): ...`,
  `feat(scope): ...`); each repository checks this.
- **CI must pass.** Each repository's checks (build, lint, layering) run on every pull request.
- **Licensing:** each repository states its licence in `LICENSE` and per-file SPDX headers. A contribution is made under
  that repository's licence; keep existing copyright and licence headers intact.
- **Derived work:** projects that distribute builds based on Phorepoc must publish their changed source as the licences
  require. Sending useful fixes back upstream is appreciated.
