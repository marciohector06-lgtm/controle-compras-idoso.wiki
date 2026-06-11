# BVA04 - Data da Compra

## Objetivo

Validar os limites da data da compra.

## Partição Avaliada

Data da compra.

### Faixa Válida

Data atual ou anterior.

### Faixa Inválida

Data futura.

## Limites da Partição

| Caso | Valor | Tipo |
|--------|--------|--------|
| CT24 | Ontem | Abaixo do limite |
| CT25 | Hoje | Limite |
| CT26 | Amanhã | Acima do limite |

## Casos de Teste

| Caso | Entrada | Resultado Esperado |
|--------|--------|--------|
| CT24 | Ontem | Aceito |
| CT25 | Hoje | Aceito |
| CT26 | Amanhã | Rejeitado |