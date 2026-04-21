# OpenAPI 3.0 Quality Gates

Use este checklist antes de finalizar a especificacao.

## Estrutura minima
- `openapi` em versao 3.0.x.
- `info.title` e `info.version` preenchidos.
- Pelo menos um `server` valido.
- `paths` com operacoes documentadas.

## Consistencia das operacoes
- `operationId` unico por operacao.
- `summary` e `description` claros e objetivos.
- Tags coerentes com o dominio.

## Parametros e serializacao
- Todo parametro tem `name`, `in`, `schema` e `required` quando aplicavel.
- Parametros de `path` sempre com `required: true`.
- Arrays/objetos em query documentados com `style` e `explode` quando necessario.

## Request body e media types
- `requestBody` apenas em operacoes que realmente recebem payload.
- `content` alinhado aos media types suportados.
- Schemas com tipos corretos, campos obrigatorios e exemplos validos.

## Responses
- Respostas de sucesso (`2xx`) e erro (`4xx`/`5xx`) documentadas.
- Cada resposta tem `description`.
- Quando houver corpo na resposta, existe `content` com schema e exemplo.

## Seguranca
- `BearerAuth` definido corretamente em `components.securitySchemes` quando necessario.
- `security` aplicado globalmente ou por operacao conforme regra de negocio.
- Endpoints publicos explicitam ausencia de seguranca quando necessario.

## Reuso e manutencao
- Objetos repetidos extraidos para `components`.
- Nomes de schemas e parametros estaveis e sem ambiguidades.
- Especificacao legivel, com organizacao consistente entre endpoints.
