# TC-TD-US04 — Cadastro de Categoria: Perfil e Nome

**Técnica:** Tabela de Decisão | **Requisito:** R10, R12

## Tabela de Decisão (regras)

| Condição | CT01 | CT02 | CT03 |
|----------|------|------|------|
| Perfil ADMIN autenticado | S | N | S |
| Nome da categoria preenchido | S | S | N |
| **Resultado esperado** | Categoria cadastrada | 403 Proibido | 400 Campo obrigatório |

## Casos de Teste por Regra (valores específicos)

A tabela acima define as regras de forma abstrata (S/N). Abaixo, cada regra vira um caso de teste com **valores concretos** para cada entrada:

| CT | Perfil do usuário | Nome informado | Resultado esperado |
|----|-------------------|----------------|--------------------|
| CT01 | ADMIN autenticado | `"Alimentação"` | 201 — Categoria cadastrada com sucesso |
| CT02 | FAMILIA autenticado | `"Alimentação"` | 403 — Acesso proibido (perfil sem permissão) |
| CT03 | ADMIN autenticado | `""` (vazio) | 400 — Campo obrigatório não preenchido |
