# TC-BVA-02 — Cadastro de Usuário: Comprimento de Senha

**Técnica:** Análise de Valor de Borda | **Requisito:** R04

Fronteira: mínimo de 8 caracteres (demais critérios mantidos constantes)

| CT | Senha | Comprimento | Resultado esperado |
|----|-------|-------------|--------------------|
| CT01 | `"Abc123!"` (7 chars) | Abaixo do mínimo | Erro: senha inválida |
| CT02 | `"Abc1234!"` (8 chars) | Na fronteira | Cadastro realizado |
| CT03 | `"Abc12345!"` (9 chars) | Acima do mínimo | Cadastro realizado |
