# DBML Quality Checklist

Use esta checklist antes de finalizar `docs/database/schema.dbml`.

- Todas as tabelas possuem PK definida (`[pk]` ou `indexes` com `[pk]`).
- Todas as FKs apontam para coluna existente e compativel em tipo.
- Direcao do relacionamento esta correta (`>`, `<`, `-`, `<>`).
- Relacionamentos cross-schema usam nome completo `schema.tabela.coluna`.
- Colunas obrigatorias usam `not null` quando aplicavel.
- Defaults estao no formato correto (`default: 1`, `default: 'x'`, `default: `now()``).
- Nomes de tabela e coluna sao consistentes e sem duplicidade semantica.
- Se N:N for fisico, existe tabela de juncao com duas FKs.
- O arquivo esta salvo exatamente em `docs/database/schema.dbml`.
