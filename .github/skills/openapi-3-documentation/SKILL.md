---
name: openapi-3-documentation
description: 'Gera e revisa documentacao OpenAPI 3.0 (YAML/JSON) com estrutura, paths, parametros, requestBody, media types, serializacao, bearer auth e exemplos. Use quando precisar criar ou atualizar especificacoes de API REST com padrao OAS 3.0.'
argument-hint: 'Descreva os endpoints, payloads, autenticacao e formato desejado (yaml/json).'
---

# OpenAPI 3.0 Documentation

Gera uma especificacao OpenAPI 3.0 completa e consistente para APIs REST, com foco em clareza, validacao e pronto para uso em Swagger UI, Redoc e pipelines de contrato.

## Quando usar
- Criar uma nova especificacao OpenAPI 3.0 do zero.
- Atualizar documentacao de endpoints existentes.
- Padronizar parametros, serializacao e exemplos.
- Adicionar autenticacao Bearer em nivel global ou por operacao.

## Entradas esperadas
- Objetivo da API e dominio de negocio.
- Lista de endpoints, metodos HTTP e fluxo principal.
- Contratos de request/response (campos, tipos, obrigatoriedade).
- Regras de autenticacao e autorizacao.
- Formato de saida: `yaml` ou `json`.

## Procedimento
1. Definir metadados basicos em `openapi`, `info` e `servers`.
2. Organizar recursos por tags e desenhar `paths` e `operations`.
3. Para cada operacao, definir `summary`, `description`, `operationId` e `tags`.
4. Declarar parametros em `path`, `query`, `header` ou `cookie` com `schema`, `required`, `example` e regras de serializacao (`style`/`explode`) quando necessario.
5. Decidir se a operacao usa `requestBody`:
- Se metodo nao tiver corpo (ex.: GET tipico), nao criar `requestBody`.
- Se tiver corpo, definir `content` por media type (`application/json`, `multipart/form-data`, etc.) com schema e exemplos.
6. Definir respostas por status code (`2xx`, `4xx`, `5xx`) com `description`, `content`, schema e exemplos realistas.
7. Reutilizar definicoes em `components` (`schemas`, `parameters`, `responses`, `securitySchemes`) para evitar duplicacao.
8. Configurar Bearer token:
- Criar `components.securitySchemes.BearerAuth` com `type: http`, `scheme: bearer` e `bearerFormat` quando aplicavel.
- Aplicar `security` globalmente ou por operacao.
9. Revisar exemplos para garantir que sejam validos e coerentes com os schemas.
10. Executar checklist de qualidade em [quality-gates](./references/quality-gates.md).

## Regras de decisao
- Use `parameters` para dados simples em URL/cabecalho/cookie; use `requestBody` para payload estruturado.
- Use `content` com multiplos media types somente quando o endpoint realmente suporta mais de um.
- Em endpoints protegidos, explicitar claramente os erros de autenticacao/autorizacao (`401`/`403`).
- Quando houver paginacao/filtros, documentar serializacao de arrays/objetos em query.

## Saida
- Especificacao OpenAPI 3.0 completa em `yaml` ou `json`.
- Estrutura consistente com componentes reutilizaveis.
- Exemplos por operacao para request e response.

## Template inicial
Comece por [openapi-3-template.yaml](./assets/openapi-3-template.yaml) e preencha endpoint por endpoint.

## Referencias oficiais
- https://swagger.io/docs/specification/v3_0/about/
- https://swagger.io/docs/specification/v3_0/basic-structure/
- https://swagger.io/docs/specification/v3_0/describing-request-body/describing-request-body/
- https://swagger.io/docs/specification/v3_0/media-types/
- https://swagger.io/docs/specification/v3_0/paths-and-operations/
- https://swagger.io/docs/specification/v3_0/describing-parameters/
- https://swagger.io/docs/specification/v3_0/serialization/
- https://swagger.io/docs/specification/v3_0/api-general-info/
- https://swagger.io/docs/specification/v3_0/authentication/bearer-authentication/
- https://swagger.io/docs/specification/v3_0/adding-examples/
