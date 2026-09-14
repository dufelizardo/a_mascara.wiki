# a_mascara

Plataforma VTT (mesa virtual) para *Vampiro: A Máscara — Edição de 20º Aniversário*. O projeto está na fase de documentação/ADR — nenhum código de aplicação existe ainda.

## Onde encontrar as coisas

- **Decisões de arquitetura:** [`doc/adr/`](https://github.com/dufelizardo/a_mascara/tree/main/doc/adr) — 19 ADRs, do conteúdo do livro (001-013) às decisões fundacionais (014-019: escopo de MVP, autenticação, privacidade/LGPD, testes, CI/CD, roadmap).
- **Escopo do primeiro lançamento:** [ADR-014](https://github.com/dufelizardo/a_mascara/blob/main/doc/adr/ADR-014.md) — o que entra no MVP e o que fica para depois.
- **Roadmap pós-MVP:** [ADR-019](https://github.com/dufelizardo/a_mascara/blob/main/doc/adr/ADR-019.md) — ordem de reintrodução do conteúdo cortado, mapeada 1:1 para os [Milestones](https://github.com/dufelizardo/a_mascara/milestones) do repositório.
- **Backlog e board:** [Project "a_mascara Roadmap"](https://github.com/orgs/dufelizardo/projects/10) — issues de MVP e épicos de cada fase.
- **Fluxo de branches e pipeline:** `developer` → `qaa` → `homologacao` → `main`, gate automatizado (`test` → `analyze` → `acceptance`) — ver [ADR-018](https://github.com/dufelizardo/a_mascara/blob/main/doc/adr/ADR-018.md).

## Material protegido por direitos autorais

Os PDFs do livro-base **não** ficam neste repositório (`doc/base/` está no `.gitignore`) — mantidos localmente, fora do controle de versão.

## Convenções

- Todo ADR segue o modelo de Michael Nygard: Contexto → Decisão → Consequências → Alternativas Descartadas.
- Página de cada fase do roadmap: crie conforme a Fase for iniciada, linkando de volta para o ADR de origem e para o Milestone correspondente.
