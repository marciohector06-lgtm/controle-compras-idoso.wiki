# TC-TD-US01 — Cadastro de Usuário: Múltiplas Condições

**Técnica:** Tabela de Decisão | **Requisito:** R01, R02, R03, R05

| Condição | CT01 | CT02 | CT03 | CT04 |
|----------|------|------|------|------|
| Nome com sobrenome | S | N | S | S |
| E-mail em formato válido | S | S | N | S |
| E-mail disponível | S | S | S | N |
| **Resultado esperado** | Cadastro realizado | Erro: nome inválido | Erro: e-mail inválido | Erro: e-mail já cadastrado |
