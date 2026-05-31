# Análise e Controle de Risco de Produto

## Tabela FMEA

| ID  | Função | Modo de Falha | Efeito | Causa | S | O | D | RPN | Ação |
|-----|--------|---------------|--------|-------|---|---|---|-----|------|
| F01 | Validar unicidade de e-mail (US-001) | Sistema aceita dois cadastros com o mesmo e-mail | Dois usuários compartilham acesso | Ausência de verificação de unicidade antes da persistência | 7 | 3 | 3 | 63 | TF01 |
| F02 | Armazenar senha com segurança (US-001) | Senha persiste em texto plano no banco | Exposição de credenciais em caso de vazamento | Hash não aplicado antes da persistência | 9 | 2 | 5 | 90 | TF02 |
| F03 | Validar nome completo no cadastro (US-001) | Sistema aceita nome sem sobrenome via API | Dados de usuário incompletos | Validação ausente no backend (apenas no frontend) | 3 | 4 | 2 | 24 | TF03 |
| F04 | Validar campo nome da categoria (US-004) | Sistema aceita categoria com nome vazio | Categorias inválidas no sistema | Validação ausente ou contornável no backend | 3 | 4 | 2 | 24 | TF04 |
| F05 | Rejeitar categoria duplicada (US-004) | Sistema aceita duas categorias com o mesmo nome | Duplicidade compromete organização da lista | Ausência de verificação de unicidade antes da persistência | 4 | 3 | 3 | 36 | TF05 |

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
    F01: [0.22, 0.67]
    F02: [0.11, 0.89]
    F03: [0.33, 0.22]
    F04: [0.35, 0.22]
    F05: [0.22, 0.33]
```
