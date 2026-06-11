# TD03 - Login

## Objetivo

Validar as regras de autenticação.

## Tabela de Decisão

| Condições | Regra 1 | Regra 2 | Regra 3 | Regra 4 |
|------------|----------|----------|----------|----------|
| Usuário existe | S | S | N | N |
| Senha correta | S | N | S | N |
| Login permitido | S | N | N | N |

## Casos de Teste

| Caso | Usuário | Senha | Resultado Esperado |
|--------|--------|--------|--------|
| CT27 | Existe | Correta | Aceito |
| CT28 | Existe | Incorreta | Rejeitado |
| CT29 | Não existe | Correta | Rejeitado |
| CT30 | Não existe | Incorreta | Rejeitado |