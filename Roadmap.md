# Roadmap

Progresso da feature `001-enum-data-dictionary-sync`, por fase, conforme
`specs/001-enum-data-dictionary-sync/tasks.md` no repositório principal.

| Fase | User Story | Prioridade | Status |
|---|---|---|---|
| 1 | Setup (infraestrutura compartilhada) | — | ✅ Concluída |
| 2 | Foundational (pré-requisitos bloqueantes) | — | ✅ Concluída |
| 3 | US1 — Primeira sincronização popula o dicionário a partir do enum | P1 (MVP) | ✅ Concluída |
| 4 | US2 — Divergência destrutiva aborta o boot | P1 | ✅ Concluída |
| 5 | US3 — Sincronização incremental só toca o que mudou | P2 | ✅ Concluída |
| 6 | US4 — Códigos removidos-mas-não-usados são aposentados, não deletados | P2 | ✅ Concluída |
| 7 | US5 — Múltiplas réplicas sobem com segurança | P2 | ✅ Concluída (lock nativo por provider + fallback para validação; ver commits `feat(core,efcore): distributed lock for concurrent-replica boot (T066-T070)` e `chore(tasks): mark T066-T070 complete (User Story 5)`) |
| 8 | Polimento e preocupações transversais (seed via `HasData`, empacotamento NuGet, CI/CD, README, auditoria de XML docs, gate final `quickstart.md` A-G) | — | ⏳ Pendente |

Legenda: ✅ Concluída = tasks marcadas `[X]`/`[x]` em `tasks.md`. ⏳ Pendente = tasks
ainda marcadas `[ ]`.

## Fase 8 — o que falta

A Fase 8 (Polish & Cross-Cutting Concerns) reúne tudo que foi deixado fora do MVP de
cada user story: estratégia de seed opcional, empacotamento, CI/CD, documentação e o
gate final de conformidade com a constitution. Tasks pendentes (T071-T080):

- **T071** — implementar a estratégia de seed opcional via `HasData` do EF Core,
  aproveitando a chave composta natural já existente.
- **T072** — teste de integração confirmando que linhas semeadas via `HasData` se
  comportam como linhas semeadas em runtime perante o diff engine.
- **T073** — reservar o ID de diagnóstico `DD0008` como constante não utilizada
  (não deve disparar nesta versão, por não haver baseline versionado no MVP).
- **T074** — configurar o empacotamento NuGet do gerador como dependência
  development-time (`analyzers/dotnet/cs`, `DevelopmentDependency=true`).
- **T075** — configurar `DataDictionary.Abstractions` como dependência transitiva
  comum do pacote consumidor principal.
- **T076** — escrever o workflow de CI que builda a solução inteira e roda os três
  projetos de teste, incluindo os testes de integração via Testcontainers.
- **T077** — escrever o workflow de release que empacota e publica os pacotes NuGet
  em uma tag de versão.
- **T078** — escrever o `README.md` da raiz do repositório, em português e inglês,
  com o exemplo copiável do enum `RacaCor`.
- **T079** — auditar a documentação XML de todo tipo/membro público introduzido nas
  fases anteriores e confirmar build limpo com `TreatWarningsAsErrors=true`.
- **T080** — rodar todos os cenários A-G de `quickstart.md` ponta a ponta contra
  `samples/Sample.Api` e a suíte de testes automatizados, como gate final de
  conformidade com a constitution.
