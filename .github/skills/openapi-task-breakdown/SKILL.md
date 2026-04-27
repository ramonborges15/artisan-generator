---
name: openapi-task-breakdown
description: 'Quebra um openapi.yaml em tasks .md pequenas, ordenadas por dependencia e prontas para um agente implementar endpoints, schemas e fluxos sem perder cobertura. Use quando precisar transformar especificacao OAS em plano executavel por agente com 1 endpoint por task.'
argument-hint: 'Informe caminho do openapi.yaml e pasta de saida das tasks (padrao: docs/tasks). A granularidade padrao e 1 endpoint por task.'
---

# OpenAPI Task Breakdown

Transforma uma especificacao OpenAPI em um pacote de tasks Markdown claro, rastreavel e executavel por agente, com ordem de implementacao e criterios de aceite.

## Quando usar
- Quando voce tem um `openapi.yaml` grande e quer dividir implementacao em partes digeriveis.
- Quando precisa gerar arquivos `.md` de orientacao para delegar execucao a agente.
- Quando quer evitar lacunas entre contrato da API e tarefas de implementacao.

## Entradas esperadas
- Caminho da especificacao OpenAPI (ex.: `docs/openapi/openapi.yaml`).
- Pasta de saida das tasks (padrao: `docs/tasks/`).
- Tamanho maximo por task: 1 endpoint por task.
- Nivel de detalhe desejado (checklist curta ou roteiro completo).

## Saida esperada
- Conjunto de arquivos `.md` em ordem de execucao.
- Um arquivo indice com sequencia, dependencias e cobertura.
- Matriz de rastreabilidade ligando cada endpoint/schema a uma task.

## Procedimento
1. Ler e mapear o contrato
- Inventariar tags, paths, operacoes, parametros, requestBody, responses e security.
- Catalogar `components` criticos: `schemas`, `parameters`, `responses`, `securitySchemes`.

2. Definir estrategia de quebra
- Prioridade 1: agrupar por contexto funcional (normalmente por tag).
- Prioridade 2: separar por dependencia tecnica (auth, componentes compartilhados, integracoes externas).
- Prioridade 3: ajustar granularidade por complexidade de cada endpoint.

3. Aplicar regras de granularidade
- Criar uma task separada para cada endpoint (`path + method`).
- Se um endpoint exigir multiplos blocos tecnicos (ex.: integracao externa + fila + persistencia), manter em uma unica task e detalhar subpassos.

4. Montar grafo de dependencia
- Primeiro: fundacao (seguranca, erros padrao, utilitarios).
- Depois: recursos centrais.
- Por ultimo: integracoes, automacoes e refinamentos.
- Registrar dependencias no topo de cada task.

5. Gerar tasks `.md`
- Criar um arquivo por task usando [task-template](./assets/task-template.md).
- Nomear com prefixo numerico para ordenar execucao, por exemplo:
  - `01-fundacao-auth-e-contratos.md`
  - `02-get-v1-oracoes-id.md`
  - `03-post-v1-oracoes.md`
- Cada task deve conter:
  - Objetivo mensuravel.
  - Escopo incluso e fora de escopo.
  - Lista de endpoints/schemas cobertos.
  - Passos de implementacao.
  - Criterios de aceite e testes minimos.

6. Gerar indice de execucao
- Criar `00-index.md` usando [task-index-template](./assets/task-index-template.md).
- Incluir tabela com: ordem, arquivo, objetivo, dependencias, cobertura OpenAPI.

7. Validar cobertura antes de entregar
- Checar se todo `path + method` aparece em exatamente uma task.
- Checar se todos schemas novos/relevantes foram alocados.
- Checar se endpoints publicos vs protegidos tem tratamento de seguranca na task correta.

## Regras de decisao
- Se uma task ficar com mais de 90 minutos de trabalho estimado, dividir.
- Se duas tasks mexem no mesmo conjunto critico de schemas, manter juntas ou explicitar contrato de fronteira.
- Se houver ambiguidade de contrato, criar task de "clarificacao de contrato" antes da implementacao.

## Checklist de qualidade
- Todas as tasks sao acionaveis sem precisar reler o OpenAPI inteiro.
- Todas possuem criterios de aceite objetivos.
- Existe ordem clara de execucao e rollback local.
- Nao existe endpoint sem dono.

## Padrao de entrega
1. Gerar/atualizar `00-index.md`.
2. Gerar arquivos de task em sequencia numerica.
3. Entregar um resumo final com:
- total de tasks
- cobertura de endpoints
- pontos ambiguos que exigem validacao humana

## Referencias
- Template de task: [task-template](./assets/task-template.md)
- Template de indice: [task-index-template](./assets/task-index-template.md)
