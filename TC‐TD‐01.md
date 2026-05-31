# TC-TD-01 — Login: Combinações de Campos

**Técnica:** Tabela de Decisão | **Requisito:** R06, R07, R08

| Condição | CT01 | CT02 | CT03 | CT04 |
|----------|------|------|------|------|
| E-mail preenchido | S | N | S | S |
| Senha preenchida | S | S | N | S |
| Credenciais válidas | S | — | — | N |
| **Resultado esperado** | Acesso ao painel | Campo obrigatório | Campo obrigatório | Credenciais inválidas |
