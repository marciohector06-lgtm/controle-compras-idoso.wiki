# TC-BVA-02 — Cadastro de Usuário: Comprimento de Senha

**Técnica:** Análise de Valor de Borda | **Requisito:** R04

Critério: senha válida tem **no mínimo 8 caracteres** (demais critérios mantidos constantes).

## Partições e Limites

O domínio do comprimento da senha foi dividido em duas partições. O teste incide no **início e no fim** de cada uma — é nos limites que o defeito costuma aparecer:

| Partição | Início | Fim | Validade |
|----------|-------:|----:|----------|
| Inválida (curta) | 0 | 7 | ❌ Rejeitar |
| Válida | 8 | máx. do sistema | ✅ Aceitar |

**Limites testados:** 7 (fim da inválida), 8 (início da válida) e 9 (logo acima do limite).

## Casos de Teste

| CT | Senha | Comprimento | Tipo | Resultado esperado |
|----|-------|-------------|------|--------------------|
| CT01 | `"Abc123!"` (7 chars) | 7 | Fim da partição inválida | Erro: senha inválida |
| CT02 | `"Abc1234!"` (8 chars) | 8 | Início da partição válida | Cadastro realizado |
| CT03 | `"Abc12345!"` (9 chars) | 9 | Acima do limite (válida) | Cadastro realizado |