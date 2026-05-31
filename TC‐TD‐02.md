# TC-TD-02 — Exclusão de Conta: Condições

**Técnica:** Tabela de Decisão | **Requisito:** R13, R14 | **Modo de falha:** F09

| Condição | CT01 | CT02 | CT03 |
|----------|------|------|------|
| Senha de confirmação informada | S | N | S |
| Senha correta | S | — | N |
| **Resultado esperado** | Conta excluída | Campo obrigatório | Erro: senha incorreta |
