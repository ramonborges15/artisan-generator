# 00 - Index das Tasks OpenAPI

## Resumo
- Fonte OpenAPI: {{caminho}}
- Total de tasks: {{numero}}
- Cobertura de endpoints: {{X/Y}}
- Schemas cobertos: {{X/Y}}

## Ordem de execucao
| Ordem | Arquivo | Objetivo | Dependencias |
|---|---|---|---|
| 01 | {{arquivo}} | {{objetivo}} | {{deps}} |
| 02 | {{arquivo}} | {{objetivo}} | {{deps}} |

## Matriz de rastreabilidade
| Endpoint/Componente | Task responsavel |
|---|---|
| GET /v1/recurso | 02-{{arquivo}} |
| components.schemas.Exemplo | 01-{{arquivo}} |

## Ambiguidades a validar
- {{ponto 1}}
- {{ponto 2}}

## Observacoes para handoff ao agente
- Execute as tasks em ordem numerica.
- Nao avance para a proxima com pendencias nos criterios de aceite.
- Em caso de conflito de contrato, pausar e abrir task de clarificacao.
