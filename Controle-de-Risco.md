# Controle de Risco

## TF01 — Verificar rejeição de e-mail duplicado
**Modo de falha:** F01

Cadastrar um usuário com `duplicado@teste.com`. Tentar cadastrar um segundo com o mesmo e-mail. Verificar resposta HTTP 409 com mensagem "E-mail já cadastrado".

## TF02 — Verificar armazenamento seguro da senha
**Modo de falha:** F02

Após cadastrar um usuário, inspecionar o campo `senha` no banco de dados. Verificar que o valor inicia com `$2b$` (hash bcrypt) e não corresponde ao valor original.

## TF03 — Verificar rejeição de nome sem sobrenome via API
**Modo de falha:** F03

Enviar `POST /usuario` com `"nome": "Caio"` (sem sobrenome). Verificar se o backend rejeita a requisição ou aceita — se aceitar, o modo de falha está ativo e a validação existe apenas no frontend.

## TF04 — Verificar rejeição de categoria com nome vazio
**Modo de falha:** F04

Enviar `POST /categorias` com `"nome": ""` e token ADMIN. O backend retorna HTTP **201** (aceita a requisição), pois o `ValidationPipe` não está configurado globalmente no NestJS. A rejeição do campo vazio existe **apenas no frontend**. O modo de falha está ativo quando a rota é acessada diretamente via API, sem passar pelo frontend.

## TF05 — Verificar rejeição de categoria duplicada
**Modo de falha:** F05

Cadastrar categoria "Medicamentos" via `POST /categorias`. Enviar a mesma requisição novamente. O backend retorna HTTP **201** nas duas tentativas, pois não há constraint de unicidade na tabela `categoria` no banco de dados. A verificação de duplicidade existe **apenas no frontend**. O modo de falha está ativo quando acessado diretamente via API.