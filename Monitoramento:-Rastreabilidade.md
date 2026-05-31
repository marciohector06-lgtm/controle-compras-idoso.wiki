# Monitoramento: Rastreabilidade

## Testes de Aceite (T)
| ID  | Descrição | User Story |
|-----|-----------|------------|
| T01 | Cadastro de usuário com dados válidos | US-001 #1 |
| T02 | Cadastro com nome sem sobrenome | US-001 #2 |
| T03 | Cadastro com e-mail em formato inválido | US-001 #3 |
| T04 | Cadastro com e-mail já cadastrado | US-001 #5 |
| T05 | Cadastro de categoria com nome válido | US-004 #1 |

## Testes de Controle de Falha (TF)
| ID   | Descrição | Modo de Falha |
|------|-----------|---------------|
| TF01 | Verificar rejeição de e-mail duplicado | F01 |
| TF02 | Verificar hash da senha no banco | F02 |
| TF03 | Verificar comportamento do backend com nome sem sobrenome | F03 |
| TF04 | Verificar rejeição de categoria com nome vazio | F04 |
| TF05 | Verificar rejeição de categoria duplicada | F05 |

## Matriz de Rastreabilidade

| Teste | R01 | R02 | R03 | R05 | R10 | R11 | R12 | F01 | F02 | F03 | F04 | F05 |
|-------|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|
| T01   | A   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   |
| T02   | -   | A   | -   | -   | -   | -   | -   | -   | -   | A   | -   | -   |
| T03   | -   | -   | A   | -   | -   | -   | -   | -   | -   | -   | -   | -   |
| T04   | -   | -   | -   | A   | -   | -   | -   | A   | -   | -   | -   | -   |
| T05   | -   | -   | -   | -   | C   | -   | -   | -   | -   | -   | -   | -   |
| TF01  | -   | -   | -   | C   | -   | -   | -   | C   | -   | -   | -   | -   |
| TF02  | -   | -   | -   | -   | -   | -   | -   | -   | P   | -   | -   | -   |
| TF03  | -   | P   | -   | -   | -   | -   | -   | -   | -   | P   | -   | -   |
| TF04  | -   | -   | -   | -   | -   | -   | C   | -   | -   | -   | C   | -   |
| TF05  | -   | -   | -   | -   | -   | C   | -   | -   | -   | -   | -   | C   |

**Estados:** A=Aprovado · C=Em construção · P=Pendente · -=Não se aplica
