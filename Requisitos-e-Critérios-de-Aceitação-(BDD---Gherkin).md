# Requisitos e Critérios de Aceitação — BDD / Gherkin

Os cenários abaixo descrevem os critérios de aceitação de cada User Story utilizando a linguagem **Gherkin** (formato BDD). Cada cenário representa um comportamento esperado do sistema e serve de base para a automação de testes.

> **Convenção:** `Dado que` = contexto inicial · `Quando` = ação do usuário · `Então` = resultado esperado.
---

## Requisitos Funcionais

Declaração dos requisitos no formato "o sistema deve / não deve". Cada requisito é validado pelos cenários Gherkin (critérios de aceitação) das seções seguintes.

| ID    | Requisito Funcional |
|-------|---------------------|
| RF-01 | O sistema deve permitir o cadastro de conta com nome completo, e-mail e senha. |
| RF-02 | O sistema deve exigir nome e sobrenome; **não deve** aceitar nome com uma única palavra. |
| RF-03 | O sistema deve validar o formato do e-mail e **não deve** aceitar e-mail mal formado. |
| RF-04 | O sistema **não deve** permitir o cadastro de e-mail já existente. |
| RF-05 | O sistema deve autenticar por e-mail e senha e **não deve** revelar qual campo está incorreto. |
| RF-06 | O sistema deve exigir confirmação de senha antes de excluir a conta e **não deve** excluir sem a senha correta. |
| RF-07 | O sistema deve exibir aviso de irreversibilidade antes de excluir a conta. |
| RF-08 | O sistema deve mover itens marcados como comprados para o histórico, retirando-os da lista de pendentes. |

---

## US-001 — Cadastrar Conta de Usuário

```gherkin
Feature: Cadastrar conta de usuário
  Como familiar cuidador
  Quero cadastrar minha conta informando nome completo, e-mail e senha
  Para acessar a plataforma e gerenciar as necessidades do idoso

  Scenario: Cadastro realizado com sucesso
    Dado que estou na tela de cadastro
    Quando preencho nome completo, e-mail válido e senha forte
    E clico em "Cadastrar"
    Então o sistema registra a conta
    E exibe mensagem de sucesso
    E redireciona para a tela de login

  Scenario: Nome sem sobrenome bloqueado
    Dado que estou na tela de cadastro
    Quando informo apenas um nome sem sobrenome
    E clico em "Cadastrar"
    Então o sistema bloqueia o cadastro
    E exibe a mensagem "Informe nome e sobrenome"

  Scenario: E-mail em formato inválido
    Dado que estou preenchendo o formulário de cadastro
    Quando informo um e-mail em formato inválido
    E clico em "Cadastrar"
    Então o sistema exibe mensagem indicando que o formato do e-mail é inválido

  Scenario: Senha fraca bloqueada
    Dado que estou preenchendo o formulário de cadastro
    Quando informo uma senha que não atende aos critérios mínimos de segurança
    E clico em "Cadastrar"
    Então o sistema impede o cadastro
    E exibe os critérios obrigatórios não atendidos

  Scenario: E-mail já cadastrado bloqueado
    Dado que o e-mail informado já existe na base de dados
    Quando submeto o formulário de cadastro
    Então o sistema bloqueia o cadastro
    E informa que o e-mail já está em uso
```

---

## US-002 — Realizar Login

```gherkin
Feature: Realizar login com e-mail e senha
  Como familiar cuidador cadastrado
  Quero realizar login utilizando meu e-mail e senha
  Para acessar o sistema e gerenciar as necessidades dos idosos assistidos

  Scenario: Login realizado com sucesso
    Dado que estou na tela de login
    Quando informo credenciais válidas
    E clico em "Entrar"
    Então o sistema autentica o usuário
    E redireciona para o painel principal

  Scenario: Credenciais inválidas
    Dado que estou na tela de login
    Quando informo e-mail ou senha incorretos
    E clico em "Entrar"
    Então o sistema exibe mensagem genérica de erro
    E mantém o usuário na tela de login

  Scenario: Campos obrigatórios vazios
    Dado que estou na tela de login
    Quando tento clicar em "Entrar" sem preencher e-mail ou senha
    Então o sistema bloqueia o envio
    E destaca os campos obrigatórios não preenchidos

  Scenario: Acesso negado após sessão expirada
    Dado que o usuário possui sessão expirada
    Quando tenta acessar uma funcionalidade protegida
    Então o sistema solicita novo login
```

---

## US-003 — Cadastrar Idoso Assistido

```gherkin
Feature: Cadastrar idoso assistido
  Como familiar cuidador autenticado
  Quero cadastrar um idoso assistido
  Para organizar as necessidades individuais de cada pessoa assistida

  Scenario: Cadastro realizado com sucesso
    Dado que estou autenticado como administrador
    Quando preencho os dados obrigatórios do idoso
    E clico em "Salvar"
    Então o sistema registra o idoso
    E o disponibiliza para associação em compras

  Scenario: Campos obrigatórios não preenchidos
    Dado que estou na tela de cadastro de idoso
    Quando tento salvar sem preencher campos obrigatórios
    Então o sistema bloqueia o envio
    E informa os campos pendentes

  Scenario: Alerta de possível duplicidade
    Dado que já existe um idoso com dados semelhantes cadastrado
    Quando informo dados semelhantes aos existentes
    Então o sistema alerta sobre a possível duplicidade

  Scenario: Cancelamento do cadastro
    Dado que iniciei o cadastro de um idoso
    Quando clico em "Cancelar"
    Então o sistema descarta os dados preenchidos
    E retorna para a tela anterior
```

---

## US-004 — Cadastrar Categoria de Item

```gherkin
Feature: Cadastrar categoria de item
  Como usuário autenticado com perfil ADMIN
  Quero cadastrar categorias de itens
  Para organizar os produtos da lista de compras de forma estruturada

  Scenario: Categoria cadastrada com sucesso
    Dado que estou autenticado como administrador
    Quando informo um nome válido para a categoria
    E clico em "Adicionar Categoria"
    Então o sistema registra a categoria
    E a disponibiliza para seleção no cadastro de itens

  Scenario: Nome duplicado bloqueado
    Dado que já existe uma categoria com o mesmo nome
    Quando tento cadastrar uma categoria com nome igual
    Então o sistema bloqueia o cadastro
    E informa que a categoria já existe

  Scenario: Campo nome vazio bloqueado
    Dado que estou na tela de gerenciamento de categorias
    Quando tento salvar sem preencher o nome da categoria
    Então o sistema impede o envio
    E destaca o campo obrigatório
```

---

## US-005 — Cadastrar Item de Compra

```gherkin
Feature: Cadastrar item de compra
  Como familiar cuidador autenticado
  Quero registrar itens necessários ao idoso
  Para que os familiares possam visualizar e atender às necessidades pendentes

  Scenario: Item cadastrado com sucesso
    Dado que estou autenticado
    Quando preencho nome do item, seleciono idoso e categoria
    E clico em "Salvar Item"
    Então o sistema registra o item
    E o adiciona à lista de pendentes

  Scenario: Campos obrigatórios não preenchidos
    Dado que estou na tela de cadastro de item
    Quando tento salvar com campos obrigatórios vazios
    Então o sistema bloqueia o envio
    E destaca os campos pendentes

  Scenario: Data e hora registrados automaticamente
    Dado que preenchi todos os campos obrigatórios do item
    Quando salvo o cadastro
    Então o sistema registra automaticamente a data e horário do cadastro

  Scenario: Cancelamento do cadastro
    Dado que iniciei o cadastro de um item
    Quando clico em "Cancelar"
    Então o sistema descarta os dados preenchidos
```

---

## US-006 — Visualizar Lista de Compras Pendentes

```gherkin
Feature: Visualizar lista de compras pendentes
  Como familiar cuidador autenticado
  Quero visualizar a lista de compras pendentes
  Para acompanhar os itens que ainda precisam ser adquiridos

  Scenario: Lista exibida com itens pendentes
    Dado que existem itens com status Pendente cadastrados
    Quando acesso a tela de pendências
    Então o sistema exibe todos os itens pendentes organizados por idoso

  Scenario: Lista vazia informada
    Dado que não existem itens pendentes
    Quando acesso a lista de pendências
    Então o sistema informa que não existem compras pendentes

  Scenario: Itens ordenados por data de cadastro
    Dado que existem vários itens pendentes
    Quando visualizo a lista
    Então os itens são apresentados ordenados por data de cadastro
```

---

## US-007 — Marcar Item como Comprado

```gherkin
Feature: Marcar item como comprado
  Como familiar cuidador autenticado
  Quero marcar itens como comprados
  Para que a lista reflita apenas necessidades ainda pendentes

  Scenario: Item marcado como comprado com sucesso
    Dado que existe um item com status Pendente
    Quando clico em "Marcar como comprado"
    Então o sistema altera o status do item para concluído

  Scenario: Item removido da lista de pendentes
    Dado que um item foi marcado como comprado
    Quando outro usuário visualiza a lista de pendentes
    Então o item não aparece mais na lista

  Scenario: Responsável e data/hora registrados
    Dado que marco um item como comprado
    Então o sistema registra o usuário responsável pela compra
    E a data e horário da conclusão
```

---

## US-008 — Visualizar Histórico de Compras

```gherkin
Feature: Visualizar histórico de compras
  Como usuário autenticado
  Quero visualizar o histórico de compras realizadas
  Para consultar registros anteriores de suprimentos adquiridos

  Scenario: Histórico exibido com sucesso
    Dado que existem compras concluídas
    Quando acesso o histórico
    Então o sistema exibe os itens comprados com detalhes completos
    E em ordem cronológica decrescente

  Scenario: Histórico vazio informado
    Dado que não existem compras concluídas
    Quando acesso o histórico
    Então o sistema informa que não existem registros disponíveis

  Scenario: Filtro por idoso aplicado
    Dado que existem compras de diferentes idosos no histórico
    Quando aplico o filtro por um idoso específico
    Então o sistema exibe apenas os registros correspondentes a esse idoso
```

---

## US-009 — Excluir Item de Compra

```gherkin
Feature: Excluir item de compra
  Como usuário autenticado
  Quero excluir itens de compra cadastrados incorretamente ou desnecessários
  Para manter a lista atualizada

  Scenario: Exclusão realizada com sucesso
    Dado que existe um item cadastrado
    Quando confirmo a exclusão do item
    Então o sistema remove o item da lista imediatamente

  Scenario: Cancelamento da exclusão
    Dado que iniciei o processo de exclusão de um item
    Quando cancelo antes da confirmação
    Então o sistema mantém o item inalterado

  Scenario: Item inexistente informado
    Dado que um item já foi removido anteriormente
    Quando tento excluí-lo novamente
    Então o sistema exibe mensagem informando que o item não existe
```

---

## US-010 — Excluir Conta e Dados Permanentemente

```gherkin
Feature: Excluir conta e dados permanentemente
  Como usuário autenticado
  Quero excluir permanentemente minha conta e todos os dados associados
  Para exercer meus direitos de privacidade conforme a LGPD

  Scenario: Aviso de irreversibilidade exibido
    Dado que acesso a funcionalidade de exclusão de conta
    Antes da confirmação final
    Então o sistema exibe aviso destacando que a exclusão é irreversível

  Scenario: Cancelamento da exclusão
    Dado que iniciei o processo de exclusão de conta
    Quando cancelo antes da confirmação final
    Então o sistema mantém a conta ativa

  Scenario: Senha incorreta bloqueia exclusão
    Dado que estou na tela de confirmação de exclusão
    Quando informo uma senha incorreta
    Então o sistema bloqueia a ação
    E informa erro de validação de senha

  Scenario: Exclusão realizada com sucesso
    Dado que estou autenticado
    Quando confirmo a exclusão da conta com a senha correta
    Então o sistema remove permanentemente todos os dados
    E encerra a sessão

  Scenario: Acesso negado após exclusão
    Dado que a conta foi removida do sistema
    Quando tento realizar login com as credenciais excluídas
    Então o sistema rejeita o acesso com mensagem genérica de erro
```
