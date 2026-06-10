# TC-PE-US04 — Cadastro de Categoria: Campo Nome

**Técnica:** Partição de Equivalência | **Requisito:** R12 | **Modo de falha:** F04

| Partição | CT | Nome | Resultado esperado |
|----------|----|------|--------------------|
| Vazio | CT01 | `""` | 400 — campo obrigatório |
| Válido | CT02 | `"Medicamentos"` | 201 — categoria cadastrada |
