### Teste da HdU 01: Validação de Login Vazio
* **Dado que** estou na tela de login.
* **Quando** eu tento clicar em "Entrar" sem preencher os campos.
* **Então** o sistema deve bloquear o acesso e exibir um alerta.

### Teste da HdU 01: Login com Sucesso
* **Dado que** estou na tela de login.
* **Quando** eu informo o e-mail `admin@familia.com` e a senha `123456`.
* **Então** o sistema deve me direcionar para a tela de Controle de Suprimentos.

### Teste da HdU 02: Cadastro de novo item com campo vazio
* **Dado que** estou na tela de cadastro de necessidades.
* **Quando** eu clico no botão "Salvar" sem preencher o nome do produto.
* **Então** o sistema deve exibir um alerta de preenchimento obrigatório e não deve salvar o registro.