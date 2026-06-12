# TC-TD-US01 — Cadastro de Usuário: Múltiplas Condições

**Técnica:** Tabela de Decisão | **Requisito:** R01, R02, R03, R05

## Tabela de Decisão (regras)

| Condição | CT01 | CT02 | CT03 | CT04 |
|----------|------|------|------|------|
| Nome com sobrenome | S | N | S | S |
| E-mail em formato válido | S | S | N | S |
| E-mail disponível | S | S | S | N |
| **Resultado esperado** | Cadastro realizado | Erro: nome inválido | Erro: e-mail inválido | Erro: e-mail já cadastrado |

## Casos de Teste por Regra (valores específicos)

A tabela acima define as regras de forma abstrata (S/N). Abaixo, cada regra (coluna) vira um caso de teste com **valores concretos** para cada entrada:

| CT | Nome | E-mail | Pré-condição | Resultado esperado |
|------|----------------|-----------------------|-------------------------------------|----------------------------------------|
| CT01 | `Caio Caetano` | `caio.novo@email.com` | e-mail inexistente na base | 201 — Cadastro realizado |
| CT02 | `Caio` | `caio.novo@email.com` | — | 400 — nome inválido (sem sobrenome) |
| CT03 | `Caio Caetano` | `caioemail.com` | — | 400 — e-mail em formato inválido |
| CT04 | `Caio Caetano` | `existente@email.com` | `existente@email.com` já cadastrado | 409 — e-mail já cadastrado |