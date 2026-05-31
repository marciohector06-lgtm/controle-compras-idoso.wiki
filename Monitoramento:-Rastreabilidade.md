# Monitoramento: Rastreabilidade

## Índice de Identificadores

### Requisitos (R)
| ID | Descrição |
|----|-----------|
| R01 | Registrar conta com dados válidos |
| R02 | Exigir nome e sobrenome |
| R03 | Validar formato de e-mail |
| R04 | Exigir senha com critérios mínimos |
| R05 | Rejeitar e-mail duplicado |
| R06 | Autenticar com credenciais válidas |
| R07 | Rejeitar credenciais inválidas |
| R08 | Exigir campos obrigatórios no login |
| R09 | Solicitar novo login após sessão expirada |
| R10 | Registrar categoria com nome válido |
| R11 | Rejeitar categoria duplicada |
| R12 | Exigir nome no cadastro de categoria |
| R13 | Excluir conta e dados permanentemente |
| R14 | Exigir confirmação por senha antes de excluir conta |
| R15 | Impedir acesso após exclusão de conta |

### Modos de Falha (F)
| ID | Descrição |
|----|-----------|
| F01 | E-mail duplicado aceito |
| F02 | Senha armazenada sem hash |
| F03 | Autenticação com senha incorreta |
| F04 | Mensagem de login específica por campo |
| F05 | Sessão sem expiração |
| F06 | Categoria com nome vazio aceita |
| F07 | Item sem vínculo ao idoso |
| F08 | Dados não removidos após exclusão de conta |
| F09 | Exclusão de conta sem confirmação por senha |
| F10 | Lista de pendentes não atualizada após marcação |

### Testes de Aceite (T)
| ID | Descrição | Requisito(s) |
|----|-----------|-------------|
| T01 | Cadastro de usuário com dados válidos | R01 |
| T02 | Cadastro com nome sem sobrenome | R02 |
| T03 | Cadastro com e-mail em formato inválido | R03 |
| T04 | Cadastro com senha fraca | R04 |
| T05 | Cadastro com e-mail já cadastrado | R05 |
| T06 | Login com credenciais válidas | R06 |
| T07 | Login com credenciais inválidas | R07 |
| T08 | Login sem preencher campos obrigatórios | R08 |
| T09 | Cadastro de categoria com nome válido | R10 |
| T10 | Exclusão de conta com confirmação | R13, R14, R15 |

### Testes de Controle de Falha (TF)
| ID | Descrição | Modo(s) de Falha |
|----|-----------|-----------------|
| TF01 | Verificar rejeição de e-mail duplicado | F01 |
| TF02 | Verificar hash da senha no banco de dados | F02 |
| TF03 | Verificar rejeição de login com senha incorreta | F03 |
| TF04 | Verificar mensagem genérica de erro no login | F04 |
| TF05 | Verificar expiração de sessão | F05 |
| TF06 | Verificar rejeição de categoria com nome vazio | F06 |
| TF07 | Verificar obrigatoriedade de idoso no item | F07 |
| TF08 | Verificar remoção completa dos dados na exclusão | F08 |
| TF09 | Verificar exigência de senha na exclusão de conta | F09 |
| TF10 | Verificar atualização da lista após marcação de item | F10 |

---

## Matriz de Rastreabilidade — Testes × Requisitos

| Teste | R01 | R02 | R03 | R04 | R05 | R06 | R07 | R08 | R09 | R10 | R11 | R12 | R13 | R14 | R15 |
|
