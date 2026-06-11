# PE04 - Cadastro de Compra

## Objetivo

Validar o valor informado para uma compra.

## Requisito Relacionado

R13 – Compra cadastrada com sucesso.
R14 – Valor negativo rejeitado.

## Partições de Equivalência

### Classe Válida

Valor maior que zero.

Exemplos:

- 10,00
- 50,00

Resultado esperado: compra cadastrada.

### Classe Inválida

Valor menor ou igual a zero.

Exemplos:

- 0
- -50

Resultado esperado: compra rejeitada.

## Casos de Teste

| Caso | Entrada | Classe | Resultado Esperado |
|--------|--------|--------|--------|
| CT19 | 50,00 | Válida | Aceito |
| CT20 | -50,00 | Inválida | Rejeitado |