# Demo log

What the automation chain did, newest first. Maintained by the **Demo Log** automation in
the Air Teams project *Air Demo [Sales]* — it rewrites the table below from the PRs and
their comments, so edit the prose around it freely but leave the markers alone.

Chain: `PR opened` → **Code Review** → **Test Coverage** → **Demo Log**

Prompts live in [`prompts/`](prompts/README.md).

<!-- DEMO-LOG:BEGIN -->
| Date | Prompt | PR | Review | Tests | Coverage |
|---|---|---|---|---|---|
| 2026-11-30 | — | [#6](https://github.com/glebmalkov-afk/air-demo/pull/6) Upgrade webjars-locator-lite 1.1.3 → 1.1.5 | clean (0) | pending | — |
| 2026-11-23 | — | [#5](https://github.com/glebmalkov-afk/air-demo/pull/5) Upgrade Spring Boot 4.0.3 → 4.0.10 | clean (0) | pending | — |
| 2026-11-19 | — | [#4](https://github.com/glebmalkov-afk/air-demo/pull/4) demo/pin petclinic image | critical (1) | none — docs/config only | — |
| 2026-11-19 | [P03](prompts/P03-pet-age.md) | [#3](https://github.com/glebmalkov-afk/air-demo/pull/3) P03: Show pet age next to birth date | concerns (1) | none — already covered | 100% → 100% |
| 2026-11-19 | [P02](prompts/P02-owner-phone-search.md) | [#2](https://github.com/glebmalkov-afk/air-demo/pull/2) Owner search by phone number (P02) | clean (0) | none — already covered | 100% → 100% |
| 2026-11-19 | [P01](prompts/P01-vet-specialties.md) | [#1](https://github.com/glebmalkov-afk/air-demo/pull/1) Add specialty filter to the vets list page | clean (0) | 3 added | 100% → 100% |
<!-- DEMO-LOG:END -->
