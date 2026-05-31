# Relatório de Execução — API Cadastrar Conta de Usuário

## Endpoint testado

`POST /usuario`

## Ambiente de testes

| Item | Valor |
|------|-------|
| Ferramenta | Postman |
| Ambiente | Local (localhost) |
| Base URL | http://localhost:3000 |
| Autenticação | Não aplicável |
| Data de execução | 31/05/2026 |

## Casos de Teste e Evidências

### CT01 — Cadastro com dados válidos

- **Resultado esperado:** 201 Created
- **Resultado obtido:** 201 Created
- **Status:** ✅ Aprovado

| Teste | Resultado |
|-------|-----------|
| Status code deve ser 201 | PASS |
| Resposta deve conter o e-mail cadastrado | PASS |
| Senha não deve aparecer na resposta | PASS |

> _[Inserir screenshot do Postman]_

---

### CT02 — E-mail em formato inválido

- **Resultado esperado:** 400 Bad Request
- **Resultado obtido:** 201 Created
- **Status:** ❌ Reprovado

| Teste | Resultado |
|-------|-----------|
| Status code deve ser 400 | FAIL |
| Resposta deve indicar erro de validação de e-mail | FAIL |

**Análise da falha:** O backend aceitou o cadastro com e-mail em formato inválido, retornando 201 em vez de 400. A validação de formato de e-mail está implementada apenas no frontend. O backend não possui o `ValidationPipe` global configurado no NestJS para aplicar o decorator `@IsEmail()` do DTO.

> _[Inserir screenshot do Postman]_

---

### CT03 — E-mail já cadastrado

- **Resultado esperado:** 409 Conflict
- **Resultado obtido:** 409 Conflict
- **Status:** ✅ Aprovado

| Teste | Resultado |
|-------|-----------|
| Status code deve ser 409 | PASS |
| Mensagem deve indicar e-mail já cadastrado | PASS |

> _[Inserir screenshot do Postman]_

---

## Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|-----------------|-----------|------------|
| 7 | 5 | 2 |

## Conclusão

CT01 e CT03 apresentaram comportamento conforme o esperado. CT02 evidenciou uma falha de validação no backend: e-mails em formato inválido são aceitos pelo servidor pois a validação existe apenas no frontend. Essa falha deve ser corrigida com a configuração global do `ValidationPipe` no NestJS.
