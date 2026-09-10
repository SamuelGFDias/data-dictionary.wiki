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
| 8 | Polimento e preocupações transversais (seed via `HasData`, empacotamento NuGet, CI/CD, README, auditoria de XML docs, gate final `quickstart.md` A-G) | — | ✅ Concluída |

Legenda: ✅ Concluída = tasks marcadas `[X]`/`[x]` em `tasks.md`. ⏳ Pendente = tasks
ainda marcadas `[ ]`.

---

**Todas as 8 fases da feature `001-enum-data-dictionary-sync` estão concluídas.** O próximo passo é a primeira publicação no NuGet (via tag de versão, usando NuGet Trusted Publishing).

## Fase 8 — Resumo de Entrega

A Fase 8 (Polish & Cross-Cutting Concerns) reuniu tudo que foi deixado fora do MVP de
cada user story: estratégia de seed opcional, empacotamento, CI/CD, documentação e o
gate final de conformidade com a constitution. **Todas as tasks foram concluídas:**

- **T071–T072**: Estratégia de seed via `HasData` (EF Core), com teste de integração validando
  comportamento idêntico ao runtime-seeding.
- **T073**: Diagnóstico `DD0008` reservado como constante não utilizada.
- **T074–T075**: Empacotamento NuGet do gerador (`analyzers/dotnet/cs`, `DevelopmentDependency=true`)
  e `DataDictionary.Abstractions` como dependência transitiva comum.
- **T076–T077**: Workflows de CI (`.github/workflows/ci.yml`, build + testes + Testcontainers) e
  release (`.github/workflows/release.yml`, publicação via NuGet Trusted Publishing/OIDC, sem
  API key de longa duração).
- **T078**: `README.md` com seções em português e inglês, incluindo exemplo `RacaCor` ponta a ponta.
- **T079**: Auditoria de documentação XML em todos os 4 projetos de `src/` e compilação limpa
  com `TreatWarningsAsErrors=true`.
- **T080** — Gate final de conformidade: todos os cenários A-G de `quickstart.md` rodados
  ponta a ponta contra `samples/Sample.Api` contra um SQL Server real (migration EF Core real +
  sincronização automática no boot). Dois bugs reais foram encontrados e corrigidos no processo:
  1) Sincronização nunca era de fato acionada no boot do sample (T080 corrigido via `feat(sample): actually invoke DataDictionarySynchronizer at startup`).
  2) Resolução de descrição via XML doc falhava silenciosamente em projetos sem `GenerateDocumentationFile` (T080 corrigido via `fix(generator): resolve XML doc summaries under DocumentationMode.None`).
  Build final limpo (58/58 testes passando).
