# data-dictionary

**DataDictionary** é uma biblioteca .NET (ainda em desenvolvimento, não publicada no
NuGet) onde um enum C# marcado é a fonte da verdade para os valores válidos de uma
coluna de banco de dados. Um source generator Roslyn lê os enums marcados e gera, em
tempo de compilação, um manifesto, o mapeamento EF Core e os conversores de valor
correspondentes. Na inicialização da aplicação, esse manifesto é sincronizado com o
banco real: mudanças não destrutivas são aplicadas automaticamente, e qualquer
divergência destrutiva aborta o boot com uma mensagem clara em vez de gravar dados
silenciosamente.

O projeto segue o GitHub Spec Kit (Spec-Driven Development). A feature atual é a
`001-enum-data-dictionary-sync`, cujos artefatos vivem em
`specs/001-enum-data-dictionary-sync/` no repositório principal.

## Navegação

- [Roadmap](Roadmap) — progresso por fase de implementação.
- [Escopo](Escopo) — o que está e o que não está coberto nesta versão (MVP).
- [Documentação Técnica](Documentacao-Tecnica) — arquitetura, contratos públicos e
  princípios de governança para quem vai contribuir ou integrar a biblioteca.
