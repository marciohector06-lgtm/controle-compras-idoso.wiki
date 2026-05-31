# Controle de Risco

Ações de controle baseadas em testes, derivadas da análise FMEA.

---

## TF01 — Verificar rejeição de e-mail duplicado

**Modo de falha controlado:** F01 — Sistema aceita dois cadastros com o mesmo e-mail

**Descrição do teste:**
Cadastrar um usuário com e-mail `duplicado@teste.com`. Em seguida, tentar cadastrar um segundo usuário com o mesmo e-mail. Verificar que o sistema retorna HTTP 409 com a mensagem `"E-mail já cadastrado"` e não cria o segundo registro.

---

## TF02 — Verificar armazenamento seguro da senha

**Modo de falha controlado:** F02 — Senha persiste em texto plano no banco de dados

**Descrição do teste:**
Após cadastrar um usuário, acessar diretamente o banco de dados e inspecionar o campo `senha` do registro criado. Verificar que o valor armazenado inicia com `$2b$` (indicador de hash bcrypt) e não corresponde ao valor original informado.

---

## TF03 — Verificar rejeição de login com senha incorreta

**Modo de falha controlado:** F03 — Sistema permite autenticação com senha incorreta

**Descrição do teste:**
Tentar realizar login com e-mail válido de usuário existente e senha incorreta. Verificar que o sistema retorna HTTP 401 (ou 400) e não fornece token de acesso.

---

## TF04 — Verificar mensagem genérica de erro no login

**Modo de falha controlado:** F04 — Mensagem de erro revela qual campo está incorreto

**Descrição do teste:**
Executar duas tentativas de login: uma com e-mail inexistente e senha qualquer, outra com e-mail válido e senha incorreta. Verificar que a mensagem de erro exibida ao usuário é textualmente idêntica nos dois casos, impedindo a identificação do campo incorreto.

---

## TF05 — Verificar expiração de sessão

**Modo de falha controlado:** F05 — Token JWT não expira

**Descrição do teste:**
Autenticar com credenciais válidas e obter o token JWT. Aguardar o tempo configurado para expiração. Tentar acessar uma rota protegida (ex: `GET /categorias`) com o token expirado. Verificar que o sistema retorna HTTP 401 e não fornece os dados solicitados.

---

## TF06 — Verificar rejeição de categoria com nome vazio

**Modo de falha controlado:** F06 — Sistema aceita categoria com nome vazio

**Descrição do teste:**
Enviar `POST /categorias` com autenticação ADMIN e body `{ "nome": "" }`. Verificar que o sistema retorna HTTP 400 com a mensagem `"É necessário informar o nome da categoria"` e não persiste o registro.

---

## TF07 — Verificar obrigatoriedade de idoso no cadastro de item

**Modo de falha controlado:** F07 — Item salvo sem vínculo ao idoso assistido

**Descrição do teste:**
Tentar cadastrar um item de compra sem selecionar o idoso associado. Verificar que o sistema bloqueia o envio do formulário e destaca o campo de seleção do idoso como obrigatório.

---

## TF08 — Verificar remoção completa dos dados na exclusão de conta

**Modo de falha controlado:** F08 — Dados do usuário permanecem no banco após exclusão

**Descrição do teste:**
Criar uma conta de usuário de teste e cadastrar dados associados (itens, etc.). Executar a exclusão da conta. Após a conclusão, consultar o banco de dados e verificar que não existem registros do usuário nas tabelas `usuario`, nem dados vinculados em outras tabelas.

---

## TF09 — Verificar exigência de senha na exclusão de conta

**Modo de falha controlado:** F09 — Sistema permite exclusão sem confirmação por senha

**Descrição do teste:**
Iniciar o processo de exclusão de conta sem informar a senha de confirmação e clicar em confirmar. Verificar que o sistema bloqueia a ação, exibe mensagem de validação do campo obrigatório e não remove a conta.

---

## TF10 — Verificar atualização da lista após marcação de item

**Modo de falha controlado:** F10 — Item marcado como comprado permanece na lista de pendentes

**Descrição do teste:**
Cadastrar um item de compra e verificar que aparece na lista de pendentes. Marcar o item como comprado. Verificar que o item desaparece da lista de pendentes e aparece no histórico de compras com status concluído.
