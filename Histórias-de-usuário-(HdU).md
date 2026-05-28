# Histórias de Usuário (HdU)

Esta página documenta as Histórias de Usuário que guiam o desenvolvimento e a modelagem de testes do **Sistema de Controle de Necessidades e Compras (Cuidado ao Idoso)**.

---

## 👥 Persona Principal
* **Cuidador/Familiar:** Pessoa responsável pela compra de insumos, medicamentos e mantimentos de um idoso da família.

---

## 📋 Backlog de Histórias de Usuário

### HdU 1 - Cadastro de Cuidador/Familiar
* **História:** Como um cuidador familiar, eu quero me cadastrar no sistema com meu e-mail, nome e uma senha forte, para que eu possa gerenciar a lista de compras com segurança.
* **Critérios de Aceitação:**
  - **Sobrenome obrigatório:** O campo nome deve exigir no mínimo duas palavras (nome e sobrenome).
  - **Sintaxe do e-mail:** O campo e-mail deve ser validado no padrão `usuario@provedor.com`.
  - **Força da senha:** A senha deve conter pelo menos 6 caracteres, 1 maiúscula, 1 minúscula, 1 número e 1 caractere especial.
  - **Feedback visual:** Uma barra indicadora deve mudar dinamicamente de cor (Vermelho, Laranja, Amarelo, Verde) conforme os critérios de força da senha forem atendidos.

### HdU 2 - Cadastro de Item de Compra
* **História:** Como um cuidador familiar autenticado, eu quero cadastrar um novo item de compra associando-o ao nome do idoso e ao familiar responsável, para que a necessidade seja exposta no painel.
* **Critérios de Aceitação:**
  - **Nome do item obrigatório:** O campo nome do item deve possuir validação de preenchimento mínimo (não aceitar vazio).
  - **Idoso destinatário:** O campo indicando para qual idoso o item se destina é obrigatório.
  - **Auditoria de familiar:** O nome do familiar responsável por realizar a compra deve ser fornecido.
  - **Elementos de teste:** Todos os campos e botões desta tela devem possuir atributos `data-testid` para permitir a execução correta de testes automatizados do Robot Framework.

### HdU 3 - Autenticação e Login
* **História:** Como um usuário já cadastrado, eu quero realizar o login informando meu e-mail e senha, para ter acesso às áreas protegidas da lista de compras.
* **Critérios de Aceitação:**
  - **Validação de credenciais:** O sistema deve verificar os dados informados contra os dados persistidos no banco de dados SQLite.
  - **Proteção de rotas:** Usuários não autenticados não devem conseguir acessar a URL da lista ou adicionar itens diretamente, sendo redirecionados para a tela de login.

### HdU 4 - Gerenciamento e Histórico da Lista
* **História:** Como um cuidador familiar, eu quero ver todos os itens pendentes e marcar um item como comprado ou arquivá-lo, para manter a lista do idoso sempre atualizada.
* **Critérios de Aceitação:**
  - **Atualização de status:** Ao clicar em "Marcar como comprado", o item deve ser movido imediatamente para a seção de itens adquiridos (histórico).
  - **Persistência local:** Em caso de reinicialização do sistema, as alterações devem permanecer atualizadas no banco.