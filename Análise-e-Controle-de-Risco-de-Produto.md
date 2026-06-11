# Análise e Controle de Risco de Produto

## Objetivo

Esta página apresenta a análise FMEA (Failure Mode and Effects Analysis) do sistema Controle de Compras para Idosos. O objetivo é identificar modos de falha do produto, seus possíveis efeitos, causas, criticidade e ações de controle baseadas em testes.

## Tabela FMEA

| ID | Função | Modo de Falha | Efeito | Causa | S | O | D | RPN | Ação |
|---|---|---|---|---|---:|---:|---:|---:|---|
| F01 | Validar unicidade de e-mail (US-001) | Sistema aceita dois cadastros com o mesmo e-mail | Dois usuários compartilham acesso | Ausência de verificação de unicidade antes da persistência | 7 | 3 | 3 | 63 | TF01 |
| F02 | Armazenar senha com segurança (US-001) | Senha persiste em texto plano no banco | Exposição de credenciais em caso de vazamento | Hash não aplicado antes da persistência | 9 | 2 | 5 | 90 | TF02 |
| F03 | Validar nome completo no cadastro (US-001) | Sistema aceita nome sem sobrenome via API | Dados de usuário incompletos | Validação ausente no backend | 3 | 4 | 2 | 24 | TF03 |
| F04 | Validar nome da categoria (US-004) | Sistema aceita categoria com nome vazio | Categorias inválidas no sistema | Validação ausente ou contornável no backend | 3 | 4 | 2 | 24 | TF04 |
| F05 | Rejeitar categoria duplicada (US-004) | Sistema aceita duas categorias com o mesmo nome | Duplicidade compromete organização da lista | Ausência de verificação de unicidade | 4 | 3 | 3 | 36 | TF05 |
| F06 | Autenticar usuário | Sistema permite login com senha incorreta | Acesso indevido ao sistema | Comparação incorreta da senha | 10 | 2 | 4 | 80 | TF06 |
| F07 | Controlar acesso administrativo | Usuário comum acessa funcionalidades administrativas | Alteração indevida de informações críticas | Falha na validação de permissões | 9 | 3 | 3 | 81 | TF07 |
| F08 | Registrar compra (US-005) | Sistema aceita valor negativo | Relatórios incorretos | Ausência de validação | 6 | 4 | 2 | 48 | TF08 |
| F09 | Registrar compra (US-005) | Sistema aceita data futura | Histórico inconsistente | Regra de negócio não implementada | 4 | 4 | 3 | 48 | TF09 |
| F10 | Excluir categoria | Sistema exclui categoria vinculada a compras | Perda de referência dos registros | Integridade referencial não tratada | 8 | 3 | 4 | 96 | TF10 |
| F11 | Consultar compras | Sistema não retorna compras do usuário logado | Usuário perde acesso ao histórico | Filtro incorreto na consulta | 7 | 3 | 3 | 63 | TF11 |
| F12 | Atualizar cadastro | Sistema permite e-mail já existente | Conflito entre usuários | Validação ausente na atualização | 7 | 3 | 3 | 63 | TF12 |
| F13 | Registrar compra | Sistema aceita descrição vazia | Dados incompletos | Validação ausente no backend | 3 | 4 | 2 | 24 | TF13 |
| F14 | Gerar relatórios | Sistema calcula total incorretamente | Informações financeiras incorretas | Erro de agregação | 8 | 2 | 5 | 80 | TF14 |
| F15 | Encerrar sessão | Token continua válido após logout | Possibilidade de acesso indevido | Invalidação de sessão não implementada | 8 | 3 | 4 | 96 | TF15 |

## Matriz FMEA — Severidade × Ocorrência

```mermaid
quadrantChart
    title Matriz de Risco FMEA — Severidade × Ocorrência
    x-axis "Baixa Ocorrência" --> "Alta Ocorrência"
    y-axis "Baixa Severidade" --> "Alta Severidade"

    quadrant-1 Risco Crítico
    quadrant-2 Risco Alto
    quadrant-3 Risco Baixo
    quadrant-4 Risco Moderado

    F01: [0.30, 0.70]
    F02: [0.20, 0.90]
    F03: [0.40, 0.30]
    F04: [0.40, 0.30]
    F05: [0.30, 0.40]

    F06: [0.20, 1.00]
    F07: [0.30, 0.90]
    F08: [0.40, 0.60]
    F09: [0.40, 0.40]
    F10: [0.30, 0.80]

    F11: [0.30, 0.70]
    F12: [0.30, 0.70]
    F13: [0.40, 0.30]
    F14: [0.20, 0.80]
    F15: [0.30, 0.80]
```

---

Link para a página de controle de risco: [Controle de Risco](../Controle-de-Risco)