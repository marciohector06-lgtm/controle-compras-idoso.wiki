# Relatório de Execução — API Cadastrar Categoria de Item

## Endpoint testado

`POST /categorias`

## Ambiente de testes

| Item | Valor |
|------|-------|
| Ferramenta | Postman |
| Ambiente | Local (localhost) |
| Base URL | http://localhost:3000 |
| Autenticação | JWT Bearer Token (perfil ADMIN) |
| Data de execução | 31/05/2026 |

## Casos de Teste e Evidências

### Setup — Login Admin

- **Resultado esperado:** 200 OK com access_token
- **Resultado obtido:** 200 OK
- **Status:** ✅ Aprovado

| Teste | Resultado |
|-------|-----------|
| Login realizado com sucesso | PASS |

> _[Inserir screenshot do Postman]_

---

### CT01 — Categoria com nome válido

- **Resultado esperado:** 201 Created
- **Resultado obtido:** 201 Created
- **Status:** ✅ Aprovado

| Teste | Resultado |
|-------|-----------|
| Status code deve ser 201 | PASS |
| Resposta deve conter o nome da categoria | PASS |
| Resposta deve conter id da categoria criada | PASS |

> _[Inserir screenshot do Postman]_

---

### CT02 — Nome de categoria vazio

- **Resultado esperado:** 400 Bad Request
- **Resultado obtido:** 201 Created
- **Status:** ❌ Reprovado

| Teste | Resultado |
|-------|-----------|
| Status code deve ser 400 | FAIL |
| Mensagem deve indicar campo obrigatório | FAIL |

**Análise da falha:** O backend aceitou o cadastro de uma categoria com nome vazio, retornando 201 em vez de 400. A validação de campo obrigatório está implementada apenas no frontend. O backend possui o decorator `@IsNotEmpty()` no DTO, porém o `ValidationPipe` global não está configurado no NestJS, o que impede a execução dos decorators de validação.

> _[Inserir screenshot do Postman]_

---

### CT03 — Sem token de autenticação

- **Resultado esperado:** 401 Unauthorized
- **Resultado obtido:** 401 Unauthorized
- **Status:** ✅ Aprovado

| Teste | Resultado |
|-------|-----------|
| Status code deve ser 401 | PASS |

> _[Inserir screenshot do Postman]_

---

## Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|-----------------|-----------|------------|
| 7 | 5 | 2 |

## Conclusão

Setup, CT01 e CT03 apresentaram comportamento conforme o esperado. CT02 evidenciou uma falha de validação no backend: nomes vazios são aceitos pelo servidor pois o `ValidationPipe` global não está configurado no NestJS.
