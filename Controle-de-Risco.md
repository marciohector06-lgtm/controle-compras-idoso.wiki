# Controle de Risco

## TF01 — Verificar rejeição de e-mail duplicado

**Modo de falha:** F01

Cadastrar um usuário com `duplicado@teste.com`. Tentar cadastrar um segundo com o mesmo e-mail. Verificar resposta HTTP 409 com mensagem "E-mail já cadastrado".

---

## TF02 — Verificar armazenamento seguro da senha

**Modo de falha:** F02

Após cadastrar um usuário, inspecionar o campo senha no banco de dados. Verificar que o valor inicia com `$2b$` (hash bcrypt) e não corresponde ao valor original.

---

## TF03 — Verificar rejeição de nome sem sobrenome via API

**Modo de falha:** F03

Enviar POST `/usuario` com `"nome": "Caio"` (sem sobrenome). Verificar se o backend rejeita a requisição ou aceita. Caso aceite, o modo de falha permanece ativo.

---

## TF04 — Verificar rejeição de categoria com nome vazio

**Modo de falha:** F04

Enviar POST `/categorias` com `"nome": ""` e token ADMIN. Verificar se o backend retorna HTTP 400. Caso aceite a requisição, o modo de falha permanece ativo.

---

## TF05 — Verificar rejeição de categoria duplicada

**Modo de falha:** F05

Cadastrar categoria "Medicamentos" via POST `/categorias`. Enviar a mesma requisição novamente. Verificar se o sistema impede a duplicidade retornando erro apropriado.

---

## TF06 — Verificar rejeição de login com senha incorreta

**Modo de falha:** F06

Cadastrar um usuário válido e tentar realizar login utilizando senha incorreta. Verificar retorno HTTP 401 Unauthorized.

---

## TF07 — Verificar restrição de acesso administrativo

**Modo de falha:** F07

Autenticar um usuário comum e acessar uma rota exclusiva para administradores. Verificar retorno HTTP 403 Forbidden.

---

## TF08 — Verificar rejeição de valor negativo em compra

**Modo de falha:** F08

Enviar POST `/compras` com valor igual a -50. Verificar se o backend rejeita a requisição retornando HTTP 400 Bad Request.

---

## TF09 — Verificar rejeição de data futura em compra

**Modo de falha:** F09

Enviar POST `/compras` contendo uma data superior à data atual. Verificar se o sistema rejeita a operação retornando HTTP 400 Bad Request.

---

## TF10 — Verificar exclusão de categoria vinculada a compras

**Modo de falha:** F10

Cadastrar uma categoria, registrar uma compra utilizando essa categoria e tentar excluí-la. Verificar se o sistema impede a exclusão ou solicita tratamento prévio dos registros associados.

---

## TF11 — Verificar recuperação correta das compras do usuário

**Modo de falha:** F11

Cadastrar compras para dois usuários diferentes. Consultar as compras utilizando um dos usuários. Verificar que apenas os registros pertencentes ao usuário autenticado são retornados.

---

## TF12 — Verificar unicidade de e-mail durante atualização cadastral

**Modo de falha:** F12

Cadastrar dois usuários distintos. Atualizar o e-mail do segundo usuário para o mesmo e-mail do primeiro. Verificar retorno HTTP 409 Conflict.

---

## TF13 — Verificar rejeição de descrição vazia em compra

**Modo de falha:** F13

Enviar POST `/compras` contendo descrição vazia. Verificar se o backend rejeita a requisição retornando HTTP 400 Bad Request.

---

## TF14 — Verificar cálculo correto do total de gastos

**Modo de falha:** F14

Cadastrar compras nos valores de R$ 50,00, R$ 25,00 e R$ 75,00. Consultar o relatório consolidado e verificar se o total apresentado é R$ 150,00.

---

## TF15 — Verificar invalidação de token após logout

**Modo de falha:** F15

Realizar login, efetuar logout e tentar acessar uma rota protegida utilizando o mesmo token. Verificar retorno HTTP 401 Unauthorized.

---

## Resumo de Priorização

| Modo de Falha | RPN | Prioridade | Status |
|---|---:|:---:|---|
| F06 | 80 | 🔴 Crítica | Implementar validação de senha imediatamente |
| F15 | 96 | 🔴 Crítica | Implementar invalidação de token em logout |
| F10 | 96 | 🔴 Crítica | Implementar integridade referencial |
| F02 | 90 | 🔴 Crítica | Implementar hash bcrypt |
| F07 | 81 | 🔴 Crítica | Validar permissões de acesso |
| F14 | 80 | 🔴 Crítica | Corrigir cálculo de agregação |
| F01 | 63 | 🟠 Alta | Adicionar constraint UNIQUE no e-mail |
| F11 | 63 | 🟠 Alta | Filtrar compras por usuário logado |
| F12 | 63 | 🟠 Alta | Validar unicidade de e-mail na atualização |
| F08 | 48 | 🟡 Média | Validar valores positivos |
| F09 | 48 | 🟡 Média | Validar data não futura |
| F03 | 24 | 🟢 Baixa | Validar nome completo no backend |
| F04 | 24 | 🟢 Baixa | Validar nome da categoria não vazio |
| F05 | 36 | 🟢 Baixa | Adicionar constraint UNIQUE na categoria |
| F13 | 24 | 🟢 Baixa | Validar descrição não vazia |

---

Link para a página de análise FMEA: [Análise e Controle de Risco de Produto](../Análise-e-Controle-de-Risco-de-Produto)