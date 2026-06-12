# TC-BVA-US01 — Cadastro de Usuário: Nome Completo

**Técnica:** Análise de Valor de Borda | **Requisito:** R02

Critério: nome válido tem **no mínimo 2 palavras** (nome + sobrenome).

## Partições e Limites

| Partição | Início | Fim | Validade |
|----------|-------:|----:|----------|
| Inválida | 0 palavra | 1 palavra | ❌ Rejeitar |
| Válida | 2 palavras | n palavras | ✅ Aceitar |

**Limites testados:** 1 (fim da partição inválida) e 2 (início da partição válida) — pontos onde o comportamento muda.

## Casos de Teste

| CT | Nome informado | Tipo | Resultado esperado |
|----|---------------|------|--------------------|
| CT01 | `""` (vazio) | Abaixo da partição inválida | Erro: campo obrigatório |
| CT02 | `"Caio"` (1 palavra) | Fim da partição inválida | Erro: informe nome e sobrenome |
| CT03 | `"Caio Caetano"` (2 palavras) | Início da partição válida | Cadastro realizado |
| CT04 | `"Caio Queiroz Caetano"` (3 palavras) | Acima do limite (válida) | Cadastro realizado |