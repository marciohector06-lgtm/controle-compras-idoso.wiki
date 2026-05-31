# TC-TD-US04 — Cadastro de Categoria: Perfil e Nome

**Técnica:** Tabela de Decisão | **Requisito:** R10, R12

| Condição | CT01 | CT02 | CT03 |
|----------|------|------|------|
| Perfil ADMIN autenticado | S | N | S |
| Nome da categoria preenchido | S | S | N |
| **Resultado esperado** | Categoria cadastrada | 403 Proibido | 400 Campo obrigatório |
