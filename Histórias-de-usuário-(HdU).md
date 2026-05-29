# Histórias de Usuário — Sistema de Controle de Necessidades e Compras para Cuidados ao Idoso

## 📋 Backlog de Histórias de Usuário

|| ID || Título || Módulo || Valor de Negócio || Prioridade (MoSCoW) || Estimativa || Dependências ||
| US-001 | Cadastrar conta de usuário | Autenticação | Permite acesso seguro à plataforma | Must Have | 5 pts | — |
| US-002 | Realizar login com e-mail e senha | Autenticação | Garante acesso autenticado ao sistema | Must Have | 3 pts | US-001 |
| US-003 | Cadastrar idoso assistido | Gestão de Idosos | Permite individualização das necessidades de cada assistido | Must Have | 5 pts | US-002 |
| US-004 | Cadastrar categoria de item | Categorização | Organiza os itens de compra por grupos lógicos | Must Have | 3 pts | US-002 |
| US-005 | Cadastrar item de compra | Gestão de Compras | Permite registrar necessidades de consumo do idoso | Must Have | 8 pts | US-003, US-004 |
| US-006 | Visualizar lista de compras pendentes | Gestão de Compras | Centraliza as demandas ativas da família | Must Have | 5 pts | US-005 |
| US-007 | Marcar item como comprado | Gestão de Compras | Atualiza o status dos suprimentos obtidos | Must Have | 5 pts | US-006 |
| US-008 | Visualizar histórico de compras | Histórico | Mantém rastreabilidade dos itens adquiridos | Should Have | 5 pts | US-007 |
| US-009 | Excluir item de compra | Gestão de Compras | Remove itens inválidos ou desnecessários | Should Have | 3 pts | US-005 |
| US-010 | Excluir conta e dados permanentemente | Dados / LGPD | Garante conformidade com a LGPD e privacidade dos dados | Must Have | 5 pts | US-002 |

---

= Especificação dos Requisitos Funcionais — Histórias de Usuário =

---

== US-001 — Cadastrar conta de usuário ==

|| Campo || Detalhe ||
| Responsável | Kevin Carvalho Iqbal |
| Módulo | Autenticação |
| Prioridade | Must Have |
| Estimativa | 5 pts |
| Dependências | — |
| Descrição | Como um '''familiar cuidador''', quero '''cadastrar minha conta informando nome completo, e-mail e senha''', para que eu possa '''acessar a plataforma e gerenciar as necessidades do idoso com segurança'''. |

=== Critérios de Aceitação ===

|| # || Critério || Dado || Quando || Então ||
| 1 | Cadastro realizado com sucesso | O usuário está na tela de cadastro | Preenche corretamente todos os campos obrigatórios e clica em "Cadastrar" | O sistema registra a conta, exibe mensagem de sucesso e redireciona para a tela de login |
| 2 | Nome incompleto | O usuário está na tela de cadastro | Informa apenas um nome sem sobrenome | O sistema bloqueia o cadastro e exibe a mensagem: "Informe nome e sobrenome" |
| 3 | E-mail inválido | O usuário está preenchendo o formulário | Informa um e-mail em formato inválido | O sistema exibe mensagem indicando que o formato do e-mail é inválido |
| 4 | Senha fraca | O usuário preenche o formulário | Informa senha que não atende aos critérios mínimos de segurança | O sistema impede o cadastro e exibe os critérios obrigatórios não atendidos |
| 5 | E-mail já cadastrado | O usuário tenta criar nova conta | Informa um e-mail já existente na base | O sistema bloqueia o cadastro e informa que o e-mail já está em uso |

---

== US-002 — Realizar login com e-mail e senha ==

|| Campo || Detalhe ||
| Responsável | Kevin Carvalho Iqbal |
| Módulo | Autenticação |
| Prioridade | Must Have |
| Estimativa | 3 pts |
| Dependências | US-001 |
| Descrição | Como um '''familiar cuidador cadastrado''', quero '''realizar login utilizando meu e-mail e senha''', para que eu possa '''acessar o sistema e gerenciar as necessidades dos idosos assistidos'''. |

=== Critérios de Aceitação ===

|| # || Critério || Dado || Quando || Então ||
| 1 | Login realizado com sucesso | O usuário está na tela de login | Informa credenciais válidas e clica em "Entrar" | O sistema autentica o usuário e redireciona para o painel principal |
| 2 | Credenciais inválidas | O usuário está na tela de login | Informa e-mail ou senha incorretos | O sistema exibe mensagem genérica de erro e mantém o usuário na tela de login |
| 3 | Campos obrigatórios vazios | O usuário está na tela de login | Tenta entrar sem preencher e-mail ou senha | O sistema bloqueia o envio e destaca os campos obrigatórios |
| 4 | Sessão expirada | O usuário possui sessão expirada | Tenta acessar funcionalidade protegida | O sistema solicita novo login |

---

== US-003 — Cadastrar idoso assistido ==

|| Campo || Detalhe ||
| Responsável | Kevin Carvalho Iqbal |
| Módulo | Gestão de Idosos |
| Prioridade | Must Have |
| Estimativa | 5 pts |
| Dependências | US-002 |
| Descrição | Como um '''familiar cuidador autenticado''', quero '''cadastrar um idoso assistido''', para que eu possa '''organizar as necessidades individuais de cada pessoa assistida'''. |

=== Critérios de Aceitação ===

|| # || Critério || Dado || Quando || Então ||
| 1 | Cadastro realizado com sucesso | O usuário está autenticado | Preenche os dados obrigatórios do idoso e salva | O sistema registra o idoso e o disponibiliza para associação em compras |
| 2 | Campos obrigatórios não preenchidos | O usuário está na tela de cadastro | Tenta salvar sem preencher campos obrigatórios | O sistema bloqueia o envio e informa os campos pendentes |
| 3 | Cadastro duplicado | O usuário tenta cadastrar um idoso já registrado | Informa dados semelhantes aos existentes | O sistema alerta sobre possível duplicidade |
| 4 | Cancelamento de cadastro | O usuário iniciou o cadastro | Clica em "Cancelar" | O sistema descarta os dados preenchidos |

---

== US-004 — Cadastrar categoria de item ==

|| Campo || Detalhe ||
| Responsável | Kevin Carvalho Iqbal |
| Módulo | Categorização |
| Prioridade | Must Have |
| Estimativa | 3 pts |
| Dependências | US-002 |
| Descrição | Como um '''usuário autenticado''', quero '''cadastrar categorias de itens''', para que eu possa '''organizar os produtos da lista de compras de forma estruturada'''. |

=== Critérios de Aceitação ===

|| # || Critério || Dado || Quando || Então ||
| 1 | Categoria cadastrada com sucesso | O usuário está autenticado | Informa nome válido para categoria e salva | O sistema registra a categoria e a disponibiliza nos cadastros de itens |
| 2 | Categoria duplicada | O usuário tenta cadastrar categoria já existente | Informa nome igual a uma categoria existente | O sistema bloqueia o cadastro e informa duplicidade |
| 3 | Campo obrigatório vazio | O usuário está na tela de cadastro | Tenta salvar sem preencher o nome da categoria | O sistema impede o envio e destaca o campo obrigatório |

---

== US-005 — Cadastrar item de compra ==

|| Campo || Detalhe ||
| Responsável | Kevin Carvalho Iqbal |
| Módulo | Gestão de Compras |
| Prioridade | Must Have |
| Estimativa | 8 pts |
| Dependências | US-003, US-004 |
| Descrição | Como um '''familiar cuidador autenticado''', quero '''registrar itens necessários ao idoso''', para que os familiares possam visualizar e atender às necessidades pendentes. |

=== Critérios de Aceitação ===

|| # || Critério || Dado || Quando || Então ||
| 1 | Cadastro realizado com sucesso | O usuário está autenticado | Preenche os dados obrigatórios do item e salva | O sistema registra o item e o adiciona à lista pendente |
| 2 | Campos obrigatórios não preenchidos | O usuário está cadastrando um item | Tenta salvar com campos vazios | O sistema bloqueia o envio e destaca os campos pendentes |
| 3 | Associação do item ao idoso | O usuário está cadastrando o item | Seleciona um idoso assistido | O sistema vincula o item ao respectivo idoso |
| 4 | Registro automático de data | O item é salvo | O cadastro é concluído | O sistema registra automaticamente data e horário do cadastro |
| 5 | Cancelamento de cadastro | O usuário iniciou o cadastro | Clica em "Cancelar" | O sistema descarta os dados preenchidos |

---
