# Histórias de Usuário

## Persona

### Maria Oliveira — Familiar Cuidadora

| Atributo | Detalhe |
|----------|---------|
| **Idade** | 45 anos |
| **Ocupação** | Professora, filha cuidadora |
| **Situação** | Cuida do pai idoso (78 anos) que mora sozinho |
| **Rotina** | Divide a responsabilidade das compras com 2 irmãos |
| **Objetivos** | Saber o que está faltando na casa do pai sem precisar ligar para todos os irmãos |
| **Frustrações** | Compras duplicadas por falta de comunicação; não saber quem já comprou o quê |
| **Tecnologia** | Usa smartphone diariamente; acessa aplicativos de mensagens e compras online |

### HU vinculada à persona

> Como **Maria (familiar cuidadora)**, quero **cadastrar minha conta informando nome completo, e-mail e senha**, para que eu possa **acessar a plataforma e gerenciar as necessidades do meu pai com segurança**.
> — US-001
### Sr. Antônio — Idoso Assistido (persona secundária)

| Atributo | Detalhe |
|----------|---------|
| **Idade** | 78 anos |
| **Situação** | Mora sozinho; recebe visitas dos filhos; toma remédios contínuos |
| **Relação com o sistema** | Indireta — é cadastrado como "idoso assistido"; não usa o app, é o beneficiário das listas gerenciadas pela família |
| **Objetivos** | Ter mercado e remédios sempre em dia sem depender da memória dos filhos |
| **Frustrações** | Ficar sem um remédio porque ninguém anotou; receber compras erradas ou duplicadas |

### HU vinculada à persona

> Como **família do Sr. Antônio (idoso assistido)**, queremos **registrar e acompanhar os itens que ele precisa**, para que **nenhuma necessidade dele seja esquecida**.
> — US-005

---
---



## Backlog de Histórias de Usuário

| ID     | Título                                | Módulo            | Valor de Negócio                                            | Prioridade (MoSCoW) | Estimativa | Dependências   |
| ------ | ------------------------------------- | ----------------- | ----------------------------------------------------------- | ------------------- | ---------- | -------------- |
| US-001 | Cadastrar conta de usuário            | Autenticação      | Permite acesso seguro à plataforma                          | Must Have           | 5 pts      | —              |
| US-002 | Realizar login com e-mail e senha     | Autenticação      | Garante acesso autenticado ao sistema                       | Must Have           | 3 pts      | US-001         |
| US-003 | Cadastrar idoso assistido             | Gestão de Idosos  | Permite individualização das necessidades de cada assistido | Must Have           | 5 pts      | US-002         |
| US-004 | Cadastrar categoria de item           | Categorização     | Organiza os itens de compra por grupos lógicos              | Must Have           | 3 pts      | US-002         |
| US-005 | Cadastrar item de compra              | Gestão de Compras | Permite registrar necessidades de consumo do idoso          | Must Have           | 8 pts      | US-003, US-004 |
| US-006 | Visualizar lista de compras pendentes | Gestão de Compras | Centraliza as demandas ativas da família                    | Must Have           | 5 pts      | US-005         |
| US-007 | Marcar item como comprado             | Gestão de Compras | Atualiza o status dos suprimentos obtidos                   | Must Have           | 5 pts      | US-006         |
| US-008 | Visualizar histórico de compras       | Histórico         | Mantém rastreabilidade dos itens adquiridos                 | Should Have         | 5 pts      | US-007         |
| US-009 | Excluir item de compra                | Gestão de Compras | Remove itens inválidos ou desnecessários                    | Should Have         | 3 pts      | US-005         |
| US-010 | Excluir conta e dados permanentemente | Dados / LGPD      | Garante conformidade com a LGPD e privacidade dos dados     | Must Have           | 5 pts      | US-002         |

---

# 📝 Especificação dos Requisitos Funcionais — Histórias de Usuário

---

## US-001 — Cadastrar conta de usuário

| Campo            | Detalhe                                                                                                                                                                                                 |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Responsável**  | Caio Queiroz Caetano                                                                                                                                                                                    |
| **Módulo**       | Autenticação                                                                                                                                                                                            |
| **Prioridade**   | Must Have                                                                                                                                                                                               |
| **Estimativa**   | 5 pts                                                                                                                                                                                                   |
| **Dependências** | —                                                                                                                                                                                                       |
| **Descrição**    | Como um **familiar cuidador**, quero **cadastrar minha conta informando nome completo, e-mail e senha**, para que eu possa **acessar a plataforma e gerenciar as necessidades do idoso com segurança**. |

| # | Critério                       | Dado                                    | Quando                                                                    | Então                                                                                    |
| - | ------------------------------ | --------------------------------------- | ------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| 1 | Cadastro realizado com sucesso | O usuário está na tela de cadastro      | Preenche corretamente todos os campos obrigatórios e clica em "Cadastrar" | O sistema registra a conta, exibe mensagem de sucesso e redireciona para a tela de login |
| 2 | Nome incompleto                | O usuário está na tela de cadastro      | Informa apenas um nome sem sobrenome                                      | O sistema bloqueia o cadastro e exibe a mensagem: "Informe nome e sobrenome"             |
| 3 | E-mail inválido                | O usuário está preenchendo o formulário | Informa um e-mail em formato inválido                                     | O sistema exibe mensagem indicando que o formato do e-mail é inválido                    |
| 4 | Senha fraca                    | O usuário preenche o formulário         | Informa senha que não atende aos critérios mínimos de segurança           | O sistema impede o cadastro e exibe os critérios obrigatórios não atendidos              |
| 5 | E-mail já cadastrado           | O usuário tenta criar nova conta        | Informa um e-mail já existente na base                                    | O sistema bloqueia o cadastro e informa que o e-mail já está em uso                      |

---

## US-002 — Realizar login com e-mail e senha

| Campo            | Detalhe                                                                                                                                                                                      |
| ---------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Responsável**  | Kevin Carvalho Iqbal                                                                                                                                                                         |
| **Módulo**       | Autenticação                                                                                                                                                                                 |
| **Prioridade**   | Must Have                                                                                                                                                                                    |
| **Estimativa**   | 3 pts                                                                                                                                                                                        |
| **Dependências** | US-001                                                                                                                                                                                       |
| **Descrição**    | Como um **familiar cuidador cadastrado**, quero **realizar login utilizando meu e-mail e senha**, para que eu possa **acessar o sistema e gerenciar as necessidades dos idosos assistidos**. |

| # | Critério                    | Dado                             | Quando                                          | Então                                                                         |
| - | --------------------------- | -------------------------------- | ----------------------------------------------- | ----------------------------------------------------------------------------- |
| 1 | Login realizado com sucesso | O usuário está na tela de login  | Informa credenciais válidas e clica em "Entrar" | O sistema autentica o usuário e redireciona para o painel principal           |
| 2 | Credenciais inválidas       | O usuário está na tela de login  | Informa e-mail ou senha incorretos              | O sistema exibe mensagem genérica de erro e mantém o usuário na tela de login |
| 3 | Campos obrigatórios vazios  | O usuário está na tela de login  | Tenta entrar sem preencher e-mail ou senha      | O sistema bloqueia o envio e destaca os campos obrigatórios                   |
| 4 | Sessão expirada             | O usuário possui sessão expirada | Tenta acessar funcionalidade protegida          | O sistema solicita novo login                                                 |

---

## US-003 — Cadastrar idoso assistido

| Campo            | Detalhe                                                                                                                                                                  |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Responsável**  | Kevin Carvalho Iqbal                                                                                                                                                     |
| **Módulo**       | Gestão de Idosos                                                                                                                                                         |
| **Prioridade**   | Must Have                                                                                                                                                                |
| **Estimativa**   | 5 pts                                                                                                                                                                    |
| **Dependências** | US-002                                                                                                                                                                   |
| **Descrição**    | Como um **familiar cuidador autenticado**, quero **cadastrar um idoso assistido**, para que eu possa **organizar as necessidades individuais de cada pessoa assistida**. |

| # | Critério                            | Dado                                             | Quando                                          | Então                                                                   |
| - | ----------------------------------- | ------------------------------------------------ | ----------------------------------------------- | ----------------------------------------------------------------------- |
| 1 | Cadastro realizado com sucesso      | O usuário está autenticado                       | Preenche os dados obrigatórios do idoso e salva | O sistema registra o idoso e o disponibiliza para associação em compras |
| 2 | Campos obrigatórios não preenchidos | O usuário está na tela de cadastro               | Tenta salvar sem preencher campos obrigatórios  | O sistema bloqueia o envio e informa os campos pendentes                |
| 3 | Cadastro duplicado                  | O usuário tenta cadastrar um idoso já registrado | Informa dados semelhantes aos existentes        | O sistema alerta sobre possível duplicidade                             |
| 4 | Cancelamento de cadastro            | O usuário iniciou o cadastro                     | Clica em "Cancelar"                             | O sistema descarta os dados preenchidos                                 |

---

## US-004 — Cadastrar categoria de item

| Campo            | Detalhe                                                                                                                                                         |
| ---------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Responsável**  | Caio Queiroz Caetano                                                                                                                                            |
| **Módulo**       | Categorização                                                                                                                                                   |
| **Prioridade**   | Must Have                                                                                                                                                       |
| **Estimativa**   | 3 pts                                                                                                                                                           |
| **Dependências** | US-002                                                                                                                                                          |
| **Descrição**    | Como um **usuário autenticado**, quero **cadastrar categorias de itens**, para que eu possa **organizar os produtos da lista de compras de forma estruturada**. |

| # | Critério                         | Dado                                             | Quando                                         | Então                                                                   |
| - | -------------------------------- | ------------------------------------------------ | ---------------------------------------------- | ----------------------------------------------------------------------- |
| 1 | Categoria cadastrada com sucesso | O usuário está autenticado                       | Informa nome válido para categoria e salva     | O sistema registra a categoria e a disponibiliza nos cadastros de itens |
| 2 | Categoria duplicada              | O usuário tenta cadastrar categoria já existente | Informa nome igual a uma categoria existente   | O sistema bloqueia o cadastro e informa duplicidade                     |
| 3 | Campo obrigatório vazio          | O usuário está na tela de cadastro               | Tenta salvar sem preencher o nome da categoria | O sistema impede o envio e destaca o campo obrigatório                  |

---

## US-005 — Cadastrar item de compra

| Campo            | Detalhe                                                                                                                                                                  |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Responsável**  | Kevin Carvalho Iqbal                                                                                                                                                     |
| **Módulo**       | Gestão de Compras                                                                                                                                                        |
| **Prioridade**   | Must Have                                                                                                                                                                |
| **Estimativa**   | 8 pts                                                                                                                                                                    |
| **Dependências** | US-003, US-004                                                                                                                                                           |
| **Descrição**    | Como um **familiar cuidador autenticado**, quero **registrar itens necessários ao idoso**, para que os familiares possam visualizar e atender às necessidades pendentes. |

| # | Critério                            | Dado                               | Quando                                         | Então                                                         |
| - | ----------------------------------- | ---------------------------------- | ---------------------------------------------- | ------------------------------------------------------------- |
| 1 | Cadastro realizado com sucesso      | O usuário está autenticado         | Preenche os dados obrigatórios do item e salva | O sistema registra o item e o adiciona à lista pendente       |
| 2 | Campos obrigatórios não preenchidos | O usuário está cadastrando um item | Tenta salvar com campos vazios                 | O sistema bloqueia o envio e destaca os campos pendentes      |
| 3 | Associação do item ao idoso         | O usuário está cadastrando o item  | Seleciona um idoso assistido                   | O sistema vincula o item ao respectivo idoso                  |
| 4 | Registro automático de data         | O item é salvo                     | O cadastro é concluído                         | O sistema registra automaticamente data e horário do cadastro |
| 5 | Cancelamento de cadastro            | O usuário iniciou o cadastro       | Clica em "Cancelar"                            | O sistema descarta os dados preenchidos                       |

---

## US-006 — Visualizar lista de compras pendentes

| Campo            | Detalhe                                                                                                                                                                    |
| ---------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Responsável**  | Kevin Carvalho Iqbal                                                                                                                                                       |
| **Módulo**       | Gestão de Compras                                                                                                                                                          |
| **Prioridade**   | Must Have                                                                                                                                                                  |
| **Estimativa**   | 5 pts                                                                                                                                                                      |
| **Dependências** | US-005                                                                                                                                                                     |
| **Descrição**    | Como um **familiar cuidador autenticado**, quero **visualizar a lista de compras pendentes**, para que eu possa **acompanhar os itens que ainda precisam ser adquiridos**. |

| # | Critério                  | Dado                               | Quando                       | Então                                                          |
| - | ------------------------- | ---------------------------------- | ---------------------------- | -------------------------------------------------------------- |
| 1 | Lista exibida com sucesso | O usuário possui itens cadastrados | Acessa a tela de pendências  | O sistema exibe todos os itens pendentes organizados por idoso |
| 2 | Lista vazia               | Não existem itens pendentes        | O usuário acessa a lista     | O sistema informa que não existem compras pendentes            |
| 3 | Ordenação dos itens       | Existem vários itens cadastrados   | O usuário visualiza a lista  | O sistema apresenta os itens ordenados por data de cadastro    |
| 4 | Atualização automática    | Um item é alterado                 | Outro usuário acessa a lista | O sistema exibe os dados atualizados em tempo real             |

---

## US-007 — Marcar item como comprado

| Campo            | Detalhe                                                                                                                                         |
| ---------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| **Responsável**  | Kevin Carvalho Iqbal                                                                                                                            |
| **Módulo**       | Gestão de Compras                                                                                                                               |
| **Prioridade**   | Must Have                                                                                                                                       |
| **Estimativa**   | 5 pts                                                                                                                                           |
| **Dependências** | US-006                                                                                                                                          |
| **Descrição**    | Como um **familiar cuidador autenticado**, quero **marcar itens como comprados**, para que a lista reflita apenas necessidades ainda pendentes. |

| # | Critério                   | Dado                            | Quando                                    | Então                                                |
| - | -------------------------- | ------------------------------- | ----------------------------------------- | ---------------------------------------------------- |
| 1 | Item marcado com sucesso   | Existe item pendente            | O usuário clica em "Marcar como comprado" | O sistema altera o status do item para concluído     |
| 2 | Atualização em tempo real  | Um item é marcado como comprado | Outro usuário visualiza a lista           | O sistema remove o item da lista de pendentes        |
| 3 | Registro do responsável    | O item é marcado como comprado  | A ação é concluída                        | O sistema registra o usuário responsável pela compra |
| 4 | Registro de data e horário | O item é concluído              | O status é atualizado                     | O sistema salva data e horário da conclusão          |

---

## US-008 — Visualizar histórico de compras

| Campo            | Detalhe                                                                                                                                                                  |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Responsável**  | Kevin Carvalho Iqbal                                                                                                                                                     |
| **Módulo**       | Histórico                                                                                                                                                                |
| **Prioridade**   | Should Have                                                                                                                                                              |
| **Estimativa**   | 5 pts                                                                                                                                                                    |
| **Dependências** | US-007                                                                                                                                                                   |
| **Descrição**    | Como um **usuário autenticado**, quero **visualizar o histórico de compras realizadas**, para que eu possa **consultar registros anteriores de suprimentos adquiridos**. |

| # | Critério                      | Dado                                 | Quando                       | Então                                                               |
| - | ----------------------------- | ------------------------------------ | ---------------------------- | ------------------------------------------------------------------- |
| 1 | Histórico exibido com sucesso | Existem compras concluídas           | O usuário acessa o histórico | O sistema exibe os itens comprados com detalhes completos           |
| 2 | Histórico vazio               | Não existem compras concluídas       | O usuário acessa o histórico | O sistema informa que não existem registros disponíveis             |
| 3 | Filtro por idoso              | Existem compras de diferentes idosos | O usuário aplica um filtro   | O sistema exibe apenas os registros correspondentes                 |
| 4 | Ordenação cronológica         | Existem múltiplos registros          | O histórico é exibido        | O sistema apresenta os registros do mais recente para o mais antigo |

---

## US-009 — Excluir item de compra

| Campo            | Detalhe                                                                                                                                                          |
| ---------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Responsável**  | Kevin Carvalho Iqbal                                                                                                                                             |
| **Módulo**       | Gestão de Compras                                                                                                                                                |
| **Prioridade**   | Should Have                                                                                                                                                      |
| **Estimativa**   | 3 pts                                                                                                                                                            |
| **Dependências** | US-005                                                                                                                                                           |
| **Descrição**    | Como um **usuário autenticado**, quero **excluir itens de compra cadastrados incorretamente ou que não sejam mais necessários**, para manter a lista atualizada. |

| # | Critério                        | Dado                         | Quando                              | Então                                                     |
| - | ------------------------------- | ---------------------------- | ----------------------------------- | --------------------------------------------------------- |
| 1 | Exclusão realizada com sucesso  | Existe item cadastrado       | O usuário confirma a exclusão       | O sistema remove o item da lista                          |
| 2 | Cancelamento da exclusão        | O usuário iniciou a exclusão | Cancela antes da confirmação        | O sistema mantém o item inalterado                        |
| 3 | Atualização automática da lista | Um item é excluído           | Outro usuário acessa a lista        | O sistema exibe a lista atualizada                        |
| 4 | Exclusão de item inexistente    | O item já foi removido       | O usuário tenta excluí-lo novamente | O sistema exibe mensagem informando que o item não existe |

---

## US-010 — Excluir conta e dados permanentemente

| Campo            | Detalhe                                                                                                                                                                                 |
| ---------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Responsável**  | Kevin Carvalho Iqbal                                                                                                                                                                    |
| **Módulo**       | Dados / LGPD                                                                                                                                                                            |
| **Prioridade**   | Must Have                                                                                                                                                                               |
| **Estimativa**   | 5 pts                                                                                                                                                                                   |
| **Dependências** | US-002                                                                                                                                                                                  |
| **Descrição**    | Como um **usuário autenticado**, quero **excluir permanentemente minha conta e todos os dados associados**, para que eu possa **exercer meus direitos de privacidade conforme a LGPD**. |

| # | Critério                       | Dado                              | Quando                                   | Então                                                          |
| - | ------------------------------ | --------------------------------- | ---------------------------------------- | -------------------------------------------------------------- |
| 1 | Exclusão realizada com sucesso | O usuário está autenticado        | Confirma a exclusão da conta             | O sistema remove permanentemente os dados e encerra a sessão   |
| 2 | Cancelamento da exclusão       | O usuário iniciou o processo      | Cancela antes da confirmação final       | O sistema mantém a conta ativa                                 |
| 3 | Confirmação inválida           | O usuário informa senha incorreta | Tenta confirmar a exclusão               | O sistema bloqueia a ação e informa erro de validação          |
| 4 | Aviso de irreversibilidade     | O usuário acessa a funcionalidade | Antes da confirmação final               | O sistema exibe aviso destacando que a exclusão é irreversível |
| 5 | Acesso negado após exclusão    | A conta foi removida              | O usuário tenta realizar login novamente | O sistema rejeita o acesso com mensagem genérica de erro       |