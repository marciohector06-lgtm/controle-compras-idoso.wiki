# Histórias de Usuário (HdU)

Este documento apresenta o backlog priorizado e a especificação detalhada das Histórias de Usuário (User Stories) do **Sistema de Controle de Necessidades e Compras (Cuidado ao Idoso)**, servindo como documento oficial para engenharia de requisitos e testes.

---

## 📋 Backlog de Histórias de Usuário (Index)

ID 

Título 

Módulo 

Valor de Negócio 

Prioridade (MoSCoW) 

Estimativa 

Dependências 

US-001 

Cadastrar conta de usuário 

Autenticação 

Permite acesso à plataforma 

Must Have 

5 pts 

— 

US-002 

Realizar login com e-mail e senha 

Autenticação 

Acesso seguro ao sistema 

Must Have 

3 pts 

US-001 

US-003 

Cadastrar idoso assistido 

Gestão de Idosos 

Permite individualização das necessidades 

Must Have 

5 pts 

US-002 

US-004 

Cadastrar categoria de item 

Categorização 

Organização e agrupamento lógico de suprimentos 

Must Have 

3 pts 

US-002 

US-005 

Cadastrar item de compra 

Gestão de Compras 

Habilita controle de necessidades ativas 

Must Have 

8 pts 

US-003, US-004 

US-006 

Visualizar lista de compras pendentes 

Gestão de Compras 

Visão geral unificada de demandas de consumo 

Must Have 

5 pts 

US-005 

US-007 

Marcar item como comprado 

Gestão de Compras 

Atualização em tempo real de suprimento obtido 

Must Have 

5 pts 

US-006 

US-008 

Visualizar histórico de compras 

Histórico 

Rastreabilidade de itens adquiridos anteriormente 

Should Have 

5 pts 

US-007 

US-009 

Excluir item de compra 

Gestão de Compras 

Manutenção e limpeza de listas inválidas 

Should Have 

3 pts 

US-005 

US-010 

Excluir conta e dados permanentemente 

Dados/LGPD 

Conformidade regulatória e privacidade de dados 

Must Have 

5 pts 

US-002 

---

## 6.2 Especificação dos Requisitos Funcionais — Histórias de Usuário

### US-001 — Cadastrar conta de usuário

**Responsável** 
Kevin Carvalho Iqbal 

**Descrição** 
Como um familiar cuidador, 
Quero cadastrar minha conta informando nome completo, e-mail e senha, 
Para que eu possa acessar a plataforma e gerenciar a lista de compras do idoso com segurança.

**Critério 1: Cadastro realizado com sucesso**
- DADO que o usuário está na tela de cadastro,
- QUANDO preenche o nome completo com pelo menos um nome e um sobrenome, informa um e-mail válido, preenche uma senha forte em conformidade com as regras de negócio e clica no botão "Cadastrar",
- ENTÃO o sistema registra a conta no banco de dados SQLite, exibe uma mensagem de sucesso na interface do sistema por 2 segundos e o redireciona automaticamente para a tela de login.

**Critério 2: Falha por nome sem sobrenome**
- DADO que o usuário está na tela de cadastro,
- QUANDO insere apenas um primeiro nome no campo de nome completo e tenta submeter o formulário,
- ENTÃO o sistema bloqueia o envio e exibe um alerta de validação de campo: "Informe nome e sobrenome".

**Critério 3: Senha fora dos padrões mínimos**
- DADO que o usuário está na tela de cadastro,
- QUANDO insere uma senha que não atende a todos os critérios estabelecidos (mínimo de 6 caracteres, letras maiúsculas, minúsculas, números e caracteres especiais),
- ENTÃO o sistema exibe dinamicamente uma barra de força de senha vermelha ou laranja e, caso o usuário tente submeter, exibe uma mensagem de erro listando quais critérios não foram atendidos.

---

### US-002 — Realizar login com e-mail e senha

**Responsável** 
Kevin Carvalho Iqbal 

**Descrição** 
Como um familiar cuidador cadastrado, 
Quero autenticar-me na aplicação informando meu e-mail e senha, 
Para obter um token de sessão válido e acessar o painel de gerenciamento do idoso.

**Critério 1: Login bem-sucedido**
- DADO que o usuário acessa a tela inicial de autenticação,
- QUANDO insere credenciais válidas e clica no botão de confirmação,
- ENTÃO o sistema gera um token JWT de sessão, armazena a sessão e libera o acesso à área restrita da lista de compras.

**Critério 2: Rejeição de credenciais incorretas**
- DADO que o usuário está na tela de login,
- QUANDO insere um e-mail não cadastrado ou uma senha incorreta e clica em enviar,
- ENTÃO o sistema bloqueia o acesso, exibe uma mensagem genérica de erro (impedindo engenharia reversa de credenciais) e mantém o usuário na tela de login.

---

### US-005 — Cadastrar item de compra

**Responsável** 
Kevin Carvalho Iqbal 

**Descrição** 
Como um familiar cuidador autenticado, 
Quero cadastrar uma necessidade do idoso especificando o nome do item, idoso receptor e o familiar responsável, 
Para que o suprimento fique visível e pendente na lista compartilhada da família.

**Critério 1: Cadastro de item com sucesso**
- DADO que o usuário está autenticado e na tela de cadastro de itens de compra,
- QUANDO preenche o nome do item, indica para qual idoso o item se destina, declara o familiar responsável e clica em "Salvar Item",
- ENTÃO o sistema armazena a requisição no banco de dados SQLite, limpa o formulário e adiciona o item na tabela de pendentes.

**Critério 2: Campos obrigatórios em branco**
- DADO que o usuário está na tela de cadastro de itens de compra,
- QUANDO tenta salvar um item com um ou mais campos obrigatórios em branco,
- ENTÃO o sistema exibe uma mensagem de erro destacando o respectivo campo e impede a submissão dos dados à API.