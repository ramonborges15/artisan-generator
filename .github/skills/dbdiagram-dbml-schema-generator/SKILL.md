---
name: dbdiagram-dbml-schema-generator
description: 'Gera modelo de base de dados em DBML para dbdiagram com tabelas, campos, chaves e relacionamentos. Use quando precisar criar ou atualizar docs/database/schema.dbml com sintaxe valida de Table, Ref e schemas.'
argument-hint: 'Descreva entidades, campos, tipos, PK/FK, cardinalidades e schemas (se houver).'
---

# DBDiagram DBML Schema Generator

Gera e atualiza um arquivo `docs/database/schema.dbml` com o modelo de dados completo em DBML, pronto para uso no dbdiagram.

## Quando usar
- Criar um schema DBML do zero para um sistema novo.
- Atualizar tabelas e relacionamentos de um schema existente.
- Modelar relacionamento entre tabelas no mesmo schema ou em schemas diferentes.
- Validar se o modelo esta consistente com a sintaxe do dbdiagram/DBML.

## Saida obrigatoria
- Sempre gerar ou atualizar exatamente: `docs/database/schema.dbml`.
- O arquivo deve conter definicoes de `Table` e `Ref` necessarias para representar o dominio.

## Entradas esperadas
- Lista de entidades (tabelas) e objetivo de cada uma.
- Campos por tabela com tipos e regras (`pk`, `not null`, `unique`, `default`, `increment`).
- Relacionamentos e cardinalidade (1:1, 1:N, N:1, N:N).
- Nome de schema quando nao for `public`.
- Regras de negocio relevantes (ex.: soft delete, composicao de chave, cascata).

## Procedimento
1. Normalizar as entidades e remover duplicidades de nomes.
2. Definir schema de cada tabela:
- Se nenhum schema for informado, usar `public` implicito (omitir prefixo).
- Se houver multiplos schemas, usar nome completo `schema.tabela`.
3. Escrever cada tabela com `Table`:
- Formato base: `Table schema_opcional.tabela { ... }`.
- Declarar colunas com tipos SQL validos para DBML.
- Aplicar settings de coluna quando necessario: `pk`, `not null`, `unique`, `default: ...`, `increment`.
- Se houver chave primaria composta, declarar em `indexes { (col1, col2) [pk] }`.
4. Modelar relacionamentos:
- `>` para many-to-one (FK na tabela da esquerda).
- `<` para one-to-many.
- `-` para one-to-one.
- `<>` para many-to-many quando a representacao logica direta for desejada.
5. Escolher forma de referencia:
- Preferir `Ref:` em bloco separado para manter leitura limpa em modelos medios/grandes.
- Usar inline `[ref: > tabela.coluna]` apenas quando simplificar sem perder clareza.
6. Para N:N fisico, preferir tabela de juncao com duas FKs e (quando aplicavel) PK composta.
7. Para cross-schema, sempre qualificar nomes completos nos `Ref` (ex.: `blog.posts.user_id > core.users.id`).
8. Revisar consistencia final com [checklist de qualidade](./references/dbml-quality-checklist.md).

## Regras de decisao
- Se a cardinalidade estiver ambigua, assumir 1:N e registrar suposicao explicitamente.
- Se houver historico/auditoria, manter colunas de tempo (`created_at`, `updated_at`) com default por expressao em backticks quando necessario.
- Se o dominio exigir portabilidade SQL, evitar recursos especificos sem confirmacao.
- Se existir conflito entre `<>` e tabela de juncao, priorizar tabela de juncao para refletir implementacao fisica real.

## Criterios de conclusao
- `docs/database/schema.dbml` existe e esta sintaticamente coerente com DBML.
- Todas as entidades solicitadas aparecem como `Table`.
- Todos os relacionamentos solicitados aparecem como `Ref` ou `ref` inline.
- Cardinalidades e direcoes de FK estao consistentes com as regras do dominio.
- Schemas e referencias cross-schema estao qualificados corretamente.

## Referencias
- https://docs.dbdiagram.io/basic-editing-experience
- https://docs.dbdiagram.io/dbml
- https://docs.dbdiagram.io/tables
- https://docs.dbdiagram.io/relationships
- https://docs.dbdiagram.io/schemas
- https://dbml.dbdiagram.io/docs
