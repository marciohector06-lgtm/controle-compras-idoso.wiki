# TD04 - Cadastro de Compra

## Objetivo

Validar as regras para cadastro de compras.

## Tabela de Decisão

| Condições | Regra 1 | Regra 2 | Regra 3 | Regra 4 |
|------------|----------|----------|----------|----------|
| Valor positivo | S | S | N | N |
| Data válida | S | N | S | N |
| Cadastro permitido | S | N | N | N |

## Casos de Teste

| Caso | Valor | Data | Resultado Esperado |
|--------|--------|--------|--------|
| CT31 | 50 | Hoje | Aceito |
| CT32 | 50 | Futuro | Rejeitado |
| CT33 | -50 | Hoje | Rejeitado |
| CT34 | -50 | Futuro | Rejeitado |