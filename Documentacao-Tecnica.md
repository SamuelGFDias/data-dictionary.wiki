# Documentação Técnica

Visão técnica para quem vai contribuir com o `DataDictionary` ou integrá-lo em uma
aplicação. Fonte: `specs/001-enum-data-dictionary-sync/plan.md` (Summary),
`specs/001-enum-data-dictionary-sync/contracts/*.md` e `.specify/memory/constitution.md`.

## Arquitetura

A solução é dividida em quatro projetos, com fronteiras que aplicam diretamente
princípios da constitution do projeto (não são apenas convenções de pasta):

- **`DataDictionary.Abstractions`** (`netstandard2.0`) — contém tudo que atravessa a
  fronteira entre o código gerado, o consumidor e o `Core`: os atributos públicos
  (`[DataDictionary]`, `[DictionaryValue]`, `[DataDictionaryDefaults]`,
  `[DataDictionaryScan]`), os modelos de manifesto compile-time e a interface
  `IDataDictionaryStore` que qualquer provider implementa. Alvo `netstandard2.0` para
  poder ser referenciado tanto pelo gerador quanto por qualquer host Roslyn (incluindo
  SDKs e IDEs mais antigos).
- **`DataDictionary.Generator`** (`netstandard2.0`) — o source generator incremental
  Roslyn (`IIncrementalGenerator`) e os analisadores que emitem os diagnósticos
  DD0001-DD0008. Lê os enums marcados (via atributo explícito ou modo de convenção) e
  gera, em tempo de compilação, o manifesto estático, o mapeamento EF Core da tabela de
  dicionário e os `ValueConverter`s. É empacotado como dependência apenas de
  desenvolvimento (`analyzers/dotnet/cs`), nunca como dependência de runtime do
  consumidor.
- **`DataDictionary.Core`** (`net10.0`) — o motor de sincronização em si: o diff engine
  que compara o manifesto compilado contra o estado persistido, o motor de políticas que
  decide se uma divergência destrutiva aborta o boot, e a orquestração de lock
  distribuído. Não referencia nenhum ORM, direta ou transitivamente — depende apenas das
  interfaces expostas por `Abstractions`, o que permite que o mesmo motor seja reusado
  por qualquer provider futuro sem alteração.
- **`DataDictionary.EntityFrameworkCore`** (`net10.0`) — o provider MVP, implementando
  `IDataDictionaryStore` sobre EF Core (SQL Server e PostgreSQL). É dono da dependência
  de ORM, expõe `ApplyDataDictionary()` para o `ModelBuilder`, e implementa os locks
  nativos por banco (`sp_getapplock` no SQL Server, `pg_advisory_lock` no PostgreSQL)
  usados pela sincronização segura entre réplicas.
- **`samples/Sample.Api`** — aplicação mínima que demonstra o fluxo completo (marcar um
  enum, subir em modo de sincronização, consultar o dicionário populado), usada também
  como base dos cenários end-to-end de `quickstart.md`.

## Contratos públicos

Os contratos abaixo, documentados em `specs/001-enum-data-dictionary-sync/contracts/`,
formam a superfície pública da biblioteca e estão sob a mesma disciplina de semver da
constitution (Princípio I): uma mudança que quebre qualquer um deles exige um bump de
versão MAJOR.

### Atributos públicos (`attributes-contract.md`)

Dois modos de marcação coexistem. No modo explícito, `[DataDictionary(enumKey)]` marca o
enum e `[DictionaryValue(code)]` marca cada membro com seu código string (e,
opcionalmente, a flag `Deprecated`). No modo de convenção, declarado uma única vez a
nível de assembly via `[assembly: DataDictionaryDefaults(...)]` e
`[assembly: DataDictionaryScan(...)]`, os códigos e descrições são derivados
automaticamente para todo enum dentro dos namespaces escaneados, sem exigir atributo por
membro. Em ambos os modos, a descrição de uma entrada é resolvida por uma cadeia de
precedência configurável: o `<summary>` da documentação XML do membro, depois
`[Description]`, depois `[Display(Name = ...)]`, e por fim o próprio nome C# do membro
como fallback final.

### Diagnósticos de build DD0001-DD0008 (`diagnostics-contract.md`)

Todo diagnóstico é parte do contrato público: seu ID, severidade e a condição que o
dispara não podem mudar sem um bump MAJOR (apenas o texto da mensagem pode evoluir em
MINOR/PATCH).

| ID | Severidade | Dispara quando |
|---|---|---|
| DD0001 | Erro | O código de um membro do enum não pôde ser resolvido por nenhuma fonte configurada (sem `[DictionaryValue]` explícito, sem doc XML, sem `[Description]`/`[Display]`, e o `CodeSource` do modo de convenção também não resolveu nada). |
| DD0002 | Erro | Dois membros do mesmo enum resolvem para o mesmo `code`. |
| DD0003 | Erro | Um `code` resolvido excede o `MaxCodeLength` configurado. |
| DD0004 | Aviso | Um membro não tem descrição resolvível e `RequireDescription=true`. |
| DD0005 | Erro | Dois enums diferentes são marcados com o mesmo `enum_key` (chave de dicionário). |
| DD0006 | Aviso | Dois membros do mesmo enum compartilham o mesmo valor numérico subjacente (alias). |
| DD0007 | Erro | Um enum `[Flags]` é marcado como fonte de dicionário. |
| DD0008 | Erro | Reservado para detectar que o `code` resolvido de um membro mudou em relação a um baseline versionado — explicitamente fora de escopo nesta versão (não há arquivo de baseline no MVP); o ID está reservado na tabela de diagnósticos mas **não é disparado** nesta feature. |

`MaxCodeLength` (usado por DD0003) tem padrão de 64 caracteres e é uma superfície de
configuração pública (`DataDictionaryDefaultsAttribute.MaxCodeLength`), não uma
constante fixa — o valor configurado é uma definição de nível de assembly e vale para
todo membro validado na compilação, seja o enum alcançado por atributo explícito ou pelo
modo de convenção.

### Pontos de entrada gerados (`generated-entrypoints-contract.md`)

O source generator emite, na própria montagem compilada do consumidor, uma classe
estática `DataDictionaryManifest` com um membro `Default` — o manifesto compilado,
construído inteiramente a partir de dados literais conhecidos em tempo de compilação
(sem reflexão, sem inspeção de atributos, sem varredura de assembly em runtime). Esse
manifesto é registrado via `services.AddDataDictionary(builder =>
builder.AddManifest(DataDictionaryManifest.Default))`, e o mapeamento EF Core é aplicado
via `modelBuilder.ApplyDataDictionary()` dentro de `OnModelCreating`, que configura as
entidades da tabela de dicionário (e do catálogo opcional, se habilitado) e aplica o
`ValueConverter` gerado para toda propriedade de entidade de negócio cujo tipo seja um
enum marcado. Os nomes desses métodos e a existência do `DataDictionaryManifest.Default`
são parte do contrato público, pois aparecem literalmente no exemplo do README exigido
pela constitution.

### O contrato `IDataDictionaryStore` (`store-contract.md`)

É a única costura entre `Core` e qualquer tecnologia de persistência. `Core` depende
apenas dessa interface (e dos tipos de manifesto compile-time); nunca referencia EF
Core, Dapper, ou qualquer outro ORM, direta ou transitivamente. A interface expõe
quatro operações: `GetCurrentAsync` (lê o estado persistido atual de um `enum_key`),
`ApplyAsync` (aplica um `SynchronizationOutcome` já resolvido — apenas inserts, updates
e desativações, nunca uma mudança destrutiva, que é decidida antes pelo motor de
políticas do `Core`), `IsCodeInUseAsync` (determina se um código está em uso por dados
de negócio, inspecionando o próprio modelo de dados do consumidor) e
`AcquireLockAsync` (tenta obter o lock distribuído de sincronização, usando o primitivo
de lock nativo de cada banco, sem dependência externa). Todo o motor de diff e o motor
de políticas do `Core` operam exclusivamente sobre tipos POCO expostos por
`Abstractions` — nada em `Core` precisa saber se a implementação por trás da interface
fala com EF Core, Dapper ou uma `DbConnection` manual.

## Princípios de governança

Resumo de cada um dos dez princípios de `.specify/memory/constitution.md`:

1. **Open Source, SemVer estrito** — todo pacote publicado segue SemVer rigorosamente;
   nenhuma mudança que quebre contrato público pode sair fora de um bump MAJOR.
2. **Separação rígida de target framework** — `Abstractions`/`Generator` só em
   `netstandard2.0`, `Core`/providers só em `net10.0`; a separação é imposta pelas
   fronteiras dos projetos, não por convenção.
3. **`Core` sem dependência de ORM** — `Core` nunca referencia EF Core, Dapper ou
   qualquer acesso a dados diretamente; tudo passa por interfaces que os providers
   implementam.
4. **Zero reflexão no caminho quente** — nada de `Enum.Parse`, `Activator.CreateInstance`
   ou inspeção de atributos em runtime de steady-state; tudo que pode ser resolvido em
   compile-time é gerado pelo source generator.
5. **Compatibilidade com Native AOT e trimming** — toda montagem de runtime (`Core` e
   providers) precisa ser publicável com Native AOT e trimming, consequência direta de
   não haver reflexão no caminho quente.
6. **Nenhum comportamento sem teste (inegociável)** — todo comportamento novo nasce com
   teste; comportamento de gerador exige snapshot tests, comportamento de provider exige
   testes de integração contra banco real via Testcontainers.
7. **Nenhuma escrita silenciosa em produção** — a biblioteca nunca sobrescreve
   silenciosamente uma divergência destrutiva; o boot aborta com mensagem acionável em
   vez de seguir com uma escrita best-effort.
8. **O consumidor é cliente do analisador** — todo erro de configuração detectável
   estaticamente vira diagnóstico de build com ID estável, nunca uma exceção descoberta
   só em runtime.
9. **API pública bilíngue e totalmente documentada** — o README documenta a biblioteca
   em português e inglês, e todo tipo/membro público carrega comentário de documentação
   XML.
10. **Todo item pendente ou débito técnico vira issue** — qualquer pendência ou débito
    técnico identificado durante o trabalho, mesmo já contornado no momento, precisa ser
    registrado como issue no repositório, documentando o que foi encontrado, a decisão
    tomada e o que ainda falta validar.
