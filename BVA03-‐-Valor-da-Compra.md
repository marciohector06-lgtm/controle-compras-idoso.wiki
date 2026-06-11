# BVA03 - Valor da Compra

## Objetivo

Validar os limites do campo valor da compra.

## Partição Avaliada

Valor monetário.

### Faixa Válida

Maior que zero.

### Faixa Inválida

Menor ou igual a zero.

## Limites da Partição

| Caso | Valor | Tipo |
|--------|--------|--------|
| CT21 | -0,01 | Abaixo do limite |
| CT22 | 0,00 | Limite |
| CT23 | 0,01 | Acima do limite |

## Casos de Teste

| Caso | Entrada | Resultado Esperado |
|--------|--------|--------|
| CT21 | -0,01 | Rejeitado |
| CT22 | 0,00 | Rejeitado |
| CT23 | 0,01 | Aceito |