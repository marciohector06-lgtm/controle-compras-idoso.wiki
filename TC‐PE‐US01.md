# TC-PE-US01 — Cadastro de Usuário: Campo E-mail

**Técnica:** Partição de Equivalência | **Requisito:** R03, R05

| Partição | CT | E-mail | Resultado esperado |
|----------|----|--------|--------------------|
| Inválido | CT01 | `emailinvalido` | 400 — e-mail inválido |
| Duplicado | CT02 | e-mail já cadastrado | 409 — e-mail já cadastrado |
| Válido | CT03 | `usuario@email.com` | 201 — cadastro realizado |
