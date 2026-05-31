# TC-BVA-US01 — Cadastro de Usuário: Nome Completo

**Técnica:** Análise de Valor de Borda | **Requisito:** R02

Fronteira: mínimo de 2 palavras (nome + sobrenome)

| CT | Nome informado | Tipo | Resultado esperado |
|----|---------------|------|--------------------|
| CT01 | `""` (vazio) | Abaixo do mínimo | Erro: campo obrigatório |
| CT02 | `"Caio"` (1 palavra) | Na fronteira inválida | Erro: informe nome e sobrenome |
| CT03 | `"Caio Caetano"` (2 palavras) | Na fronteira válida | Cadastro realizado |
| CT04 | `"Caio Queiroz Caetano"` (3 palavras) | Acima do mínimo | Cadastro realizado |
