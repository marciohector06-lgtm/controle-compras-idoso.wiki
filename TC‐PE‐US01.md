# TC-PE-US01 — Cadastro de Usuário: Campo E-mail

**Técnica:** Partição de Equivalência | **Requisito:** R03, R05

## Partições de Equivalência — Campo E-mail

A entrada **e-mail** foi dividida em classes de equivalência. Cada classe agrupa valores tratados da mesma forma pelo sistema, então basta testar um representante de cada uma:

- P1 — Válida:** e-mail bem formado (parte local + `@` + domínio com `.`) e ainda não cadastrado na base. Ex.: `usuario@email.com`.
- P2 — Inválida por formato:** string sem `@` e/ou sem domínio/ponto, que não representa um e-mail. Ex.: `emailinvalido`.
- P3 — Inválida por duplicidade:** formato correto, porém já existente na base (viola a unicidade — RN02.3). Ex.: um e-mail já cadastrado.

## Casos de Teste

| Partição | CT | E-mail | Resultado esperado |
|----------|----|--------|--------------------|
| P2 — Inválida (formato) | CT01 | `emailinvalido` | 400 — e-mail inválido |
| P3 — Inválida (duplicado) | CT02 | e-mail já cadastrado | 409 — e-mail já cadastrado |
| P1 — Válida | CT03 | `usuario@email.com` | 201 — cadastro realizado |