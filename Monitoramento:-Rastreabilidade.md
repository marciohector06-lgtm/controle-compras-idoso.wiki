# Monitoramento: Rastreabilidade

## Testes de Aceite (T)

| ID  | Descrição                             | Requisito |
| --- | ------------------------------------- | --------- |
| T01 | Cadastro de usuário com dados válidos | R01       |
| T02 | Cadastro com nome sem sobrenome       | R02       |
| T03 | Cadastro com e-mail inválido          | R03       |
| T04 | Cadastro com senha fraca              | R04       |
| T05 | Cadastro com e-mail duplicado         | R05       |
| T06 | Login com credenciais válidas         | R06       |
| T07 | Login com senha incorreta             | R07       |
| T08 | Cadastro de categoria válida          | R10       |
| T09 | Cadastro de categoria duplicada       | R11       |
| T10 | Cadastro de categoria com nome vazio  | R12       |
| T11 | Cadastro de compra com valor válido   | R13       |
| T12 | Cadastro de compra com valor negativo | R14       |
| T13 | Cadastro de compra com data futura    | R15       |
| T14 | Consulta das compras do usuário       | R16       |
| T15 | Logout do sistema                     | R17       |

---

## Testes de Controle de Falha (TF)

| ID   | Descrição                                    | Modo de Falha |
| ---- | -------------------------------------------- | ------------- |
| TF01 | Verificar rejeição de e-mail duplicado       | F01           |
| TF02 | Verificar hash da senha no banco             | F02           |
| TF03 | Verificar nome sem sobrenome via API         | F03           |
| TF04 | Verificar categoria com nome vazio           | F04           |
| TF05 | Verificar categoria duplicada                | F05           |
| TF06 | Verificar login com senha incorreta          | F06           |
| TF07 | Verificar acesso administrativo indevido     | F07           |
| TF08 | Verificar valor negativo em compra           | F08           |
| TF09 | Verificar data futura em compra              | F09           |
| TF10 | Verificar exclusão de categoria vinculada    | F10           |
| TF11 | Verificar retorno das compras do usuário     | F11           |
| TF12 | Verificar unicidade de e-mail na atualização | F12           |
| TF13 | Verificar descrição vazia em compra          | F13           |
| TF14 | Verificar cálculo correto dos gastos         | F14           |
| TF15 | Verificar invalidação de token após logout   | F15           |

---

## Legenda dos Requisitos

| ID  | Descrição                           |
| --- | ----------------------------------- |
| R01 | Cadastro realizado com sucesso      |
| R02 | Nome deve possuir sobrenome         |
| R03 | E-mail deve possuir formato válido  |
| R04 | Senha fraca deve ser rejeitada      |
| R05 | E-mail duplicado deve ser rejeitado |
| R06 | Login realizado com sucesso         |
| R07 | Senha incorreta deve ser rejeitada  |
| R10 | Categoria válida cadastrada         |
| R11 | Categoria duplicada rejeitada       |
| R12 | Nome da categoria obrigatório       |
| R13 | Compra cadastrada com sucesso       |
| R14 | Valor negativo rejeitado            |
| R15 | Data futura rejeitada               |
| R16 | Consulta apenas compras do usuário  |
| R17 | Logout invalida a sessão            |

---

## Matriz de Rastreabilidade

| Teste | R01 | R02 | R03 | R04 | R05 | R06 | R07 | R10 | R11 | R12 | R13 | R14 | R15 | R16 | R17 | F01 | F02 | F03 | F04 | F05 | F06 | F07 | F08 | F09 | F10 | F11 | F12 | F13 | F14 | F15 |
| ----- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T01   | A   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   |
| T02   | -   | A   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | A   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   |
| T03   | -   | -   | A   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   |
| T04   | -   | -   | -   | A   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   |
| T05   | -   | -   | -   | -   | A   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | A   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   |
| T06   | -   | -   | -   | -   | -   | A   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   |
| T07   | -   | -   | -   | -   | -   | -   | A   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | A   | -   | -   | -   | -   | -   | -   | -   | -   | -   |
| T08   | -   | -   | -   | -   | -   | -   | -   | A   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   |
| T09   | -   | -   | -   | -   | -   | -   | -   | -   | A   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | A   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   |
| T10   | -   | -   | -   | -   | -   | -   | -   | -   | -   | A   | -   | -   | -   | -   | -   | -   | -   | -   | A   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   |
| T11   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | A   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | A   | -   | -   | -   | -   | -   | -   | -   |
| T12   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | A   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | A   | -   | -   | -   | -   | -   | -   | -   |
| T13   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | A   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | A   | -   | -   | -   | -   | -   | -   |
| T14   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | A   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | A   | -   | -   | -   | -   |
| T15   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | A   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | A   |
| TF01  | -   | -   | -   | -   | C   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | C   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   |
| TF02  | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | P   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   |
| TF03  | -   | P   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | P   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   |
| TF04  | -   | -   | -   | -   | -   | -   | -   | -   | -   | C   | -   | -   | -   | -   | -   | -   | -   | -   | C   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   |
| TF05  | -   | -   | -   | -   | -   | -   | -   | -   | C   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | C   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   |
| TF06  | -   | -   | -   | -   | -   | -   | C   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | C   | -   | -   | -   | -   | -   | -   | -   | -   | -   |
| TF07  | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | C   | -   | -   | -   | -   | -   | -   | -   | -   |
| TF08  | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | C   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | C   | -   | -   | -   | -   | -   | -   | -   |
| TF09  | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | C   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | C   | -   | -   | -   | -   | -   | -   |
| TF10  | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   
