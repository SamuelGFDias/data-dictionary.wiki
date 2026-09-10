# Escopo

Fonte: seções "User Scenarios & Testing" e "Out of Scope (MVP)" de
`specs/001-enum-data-dictionary-sync/spec.md`.

## User Stories

### 1. Primeira sincronização popula o dicionário a partir do enum (P1)

Um desenvolvedor marca um enum C# existente (por exemplo `RacaCor`) como fonte de
dicionário, com seus membros associados a códigos string. Ao subir a aplicação em modo
de sincronização contra um banco vazio, a tabela de dicionário é populada
automaticamente, uma linha por membro do enum, sem SQL manual e sem planilha. É a
prioridade mais alta porque é a própria proposta de valor da biblioteca: sem uma
primeira sincronização funcionando, nada mais no restante da feature tem sentido —
é a menor fatia possível que já elimina o problema da planilha desatualizada para um
enum.

### 2. Divergência destrutiva aborta o boot (P1)

Quando um membro é removido de um enum mas seu código ainda é referenciado por dados de
negócio, a aplicação não pode simplesmente órfão ou renomear silenciosamente esses
dados — ela precisa recusar o boot e explicar exatamente o que está errado. É prioridade
máxima porque é essa garantia que torna a sincronização automática confiável em
produção: sem ela, a biblioteca seria apenas "uma forma automatizada de corromper dados
silenciosamente", pior que a planilha manual que ela substitui. Precisa existir antes de
qualquer time rodar o modo de sincronização com escrita contra um banco real.

### 3. Sincronização incremental só toca o que mudou (P2)

Meses depois da primeira sincronização, um desenvolvedor adiciona um novo membro a um
enum já dicionarizado. No próximo deploy, apenas essa nova entrada é gravada; todas as
outras linhas — incluindo seu timestamp de atualização — permanecem intocadas. Confirma
que a biblioteca é segura para uso rotineiro e repetido ao longo da vida de um projeto,
não apenas como ferramenta de importação única. Depende da Story 1 (precisa já existir
um dicionário para atualizar), mas é verificável independentemente do comportamento de
fail-fast ou de locking.

### 4. Códigos removidos-mas-não-usados são aposentados, não deletados (P2)

Quando um membro é removido de um enum e seu código nunca foi de fato usado em nenhuma
tabela de negócio, a entrada correspondente no dicionário é marcada como inativa em vez
de deletada, preservando o histórico para quem precisar interpretar registros ou
relatórios antigos, enquanto o boot segue normalmente. É o que torna o comportamento de
fail-fast da Story 2 tolerável na prática — os times precisam de um caminho para
aposentar códigos genuinamente não usados sem uma intervenção manual no banco a cada
vez. Constrói diretamente sobre a distinção "em uso / não em uso" da Story 2.

### 5. Múltiplas réplicas sobem com segurança (P2)

Uma aplicação com várias instâncias em execução é implantada de uma vez, todas
iniciando em modo de sincronização simultaneamente. Exatamente uma delas realiza a
sincronização; as demais detectam que a sincronização já está em andamento e prosseguem
sem tentar uma escrita conflitante nem falhar o deploy. É tratada como story própria
porque qualquer alvo de implantação real (containers, múltiplas réplicas, reinícios em
rolagem) viola a suposição de escritor único implícita nas Stories 1-4 a menos que isso
seja tratado — e é ortogonal à lógica de diff/fail-fast, sendo testável de forma
independente mesmo com um dicionário trivial.

## Fora de escopo nesta versão (MVP)

- Um provider baseado em Dapper (nesta feature só o provider da família
  objeto-relacional descrita em FR-012 é entregue).
- Exportação do dicionário para SQL ou CSV.
- Uma interface de linha de comando (CLI) para inspecionar ou gerenciar o dicionário.
- Um arquivo de baseline versionado usado para detectar que o código de um membro
  existente mudou entre builds (ou seja, o caso de colisão da FR-019 é detectado contra
  o banco de dados ao vivo na inicialização, não contra um arquivo de baseline de
  compile-time, nesta feature).
- Suporte a enums `[Flags]` como fonte de dicionário.
- Geração automática de scripts de migração de banco de dados para o schema da própria
  tabela de dicionário.
