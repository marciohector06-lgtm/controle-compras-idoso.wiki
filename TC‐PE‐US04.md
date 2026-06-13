# TC-PE-US04 — Cadastro de Categoria: Campo Nome

**Técnica:** Partição de Equivalência | **Requisito:** R12 | **Modo de falha:** F04

## Partições de Equivalência — Campo Nome

A entrada **nome da categoria** foi dividida em classes de equivalência. Cada classe agrupa valores tratados da mesma forma pelo sistema, então basta testar um representante de cada uma:

- **P1 — Válida:** string não vazia com texto significativo. Ex.: `"Medicamentos"`.
- **P2 — Inválida (vazia):** string vazia `""` — campo obrigatório não preenchido.

## Casos de Teste

| Partição | CT | Nome | Resultado esperado |
|----------|----|------|--------------------|
| P2 — Inválida (vazio) | CT01 | `""` | 400 — campo obrigatório |
| P1 — Válida | CT02 | `"Medicamentos"` | 201 — categoria cadastrada |
