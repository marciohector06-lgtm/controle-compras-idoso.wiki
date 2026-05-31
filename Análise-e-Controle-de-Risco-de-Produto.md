# Análise e Controle de Risco de Produto

## Tabela FMEA

| ID  | Função | Modo de Falha | Efeito da Falha | Causa Potencial | S | O | D | RPN | Ação de Controle |
|-----|--------|---------------|-----------------|-----------------|---|---|---|-----|-----------------|
| F01 | Validar unicidade de e-mail no cadastro | Sistema aceita dois cadastros com o mesmo e-mail | Dois usuários compartilham e-mail; acesso à conta incorreta | Ausência de verificação de unicidade antes da persistência | 7 | 3 | 3 | 63 | TF01: Tentar cadastrar dois usuários com o mesmo e-mail e verificar resposta 409 |
| F02 | Armazenar senha com segurança | Senha persiste em texto plano no banco de dados | Exposição de credenciais de todos os usuários em caso de vazamento | Hash não aplicado antes da persistência | 9 | 2 | 5 | 90 | TF02: Inspecionar o banco após cadastro e confirmar que o campo senha contém hash bcrypt |
| F03 | Autenticar usuário com credenciais | Sistema permite autenticação com senha incorreta | Acesso não autorizado à conta do usuário | Comparação incorreta entre senha informada e hash armazenado | 9 | 2 | 2 | 36 | TF03: Tentar login com senha errada e verificar que o acesso é negado |
| F04 | Exibir mensagem de erro no login | Mensagem de erro revela qual campo está incorreto | Permite enumeração de usuários cadastrados | Mensagens de erro específicas por campo em vez de genérica | 5 | 5 | 3 | 75 | TF04: Comparar mensagens de erro para e-mail incorreto e senha incorreta e verificar que são idênticas |
| F05 | Controlar expiração de sessão | Token JWT não expira, mantendo sessão ativa indefinidamente | Acesso não autorizado via dispositivo compartilhado ou token roubado | Expiração não configurada ou renovação automática indevida | 7 | 5 | 5 | 175 | TF05: Aguardar expiração do token e tentar acessar rota protegida; verificar resposta 401 |
| F06 | Validar campo nome da categoria | Sistema aceita categoria com nome vazio | Categorias inválidas poluem o sistema e confundem o usuário | Validação ausente ou contornável no backend | 3 | 4 | 2 | 24 | TF06: Enviar POST /categorias com nome vazio e verificar resposta 400 |
| F07 | Associar item de compra ao idoso | Item salvo sem vínculo ao idoso assistido | Item sem contexto; impossível identificar para qual idoso se destina | Campo de idoso não validado como obrigatório | 6 | 3 | 3 | 54 | TF07: Tentar cadastrar item sem selecionar idoso e verificar que o sistema bloqueia |
| F08 | Remover permanentemente dados do usuário | Dados do usuário permanecem no banco após exclusão da conta | Violação da LGPD; dados pessoais mantidos sem consentimento | Soft delete em vez de exclusão física, ou ausência de cascade delete | 9 | 4 | 6 | 216 | TF08: Excluir conta e verificar no banco se todos os registros associados foram removidos |
| F09 | Exigir confirmação antes de excluir conta | Sistema permite exclusão sem confirmação por senha | Exclusão acidental ou por acesso indevido ao dispositivo | Etapa de validação de senha ausente no fluxo de exclusão | 8 | 3 | 2 | 48 | TF09: Tentar excluir conta sem informar senha e verificar que a ação é bloqueada |
| F10 | Atualizar status do item após marcação | Item marcado como comprado permanece na lista de pendentes | Usuário confundido pela lista desatualizada; possível recompra desnecessária | Falha na atualização do estado na persistência ou ausência de reatividade na interface | 5 | 3 | 2 | 30 | TF10: Marcar item como comprado e verificar que é removido da lista de pendentes |

**Legenda:**
- **S** — Severidade (1–10): gravidade do efeito caso a falha ocorra
- **O** — Ocorrência (1–10): probabilidade de a falha ocorrer
- **D** — Detecção (1–10): dificuldade de detectar a falha antes de chegar ao usuário
- **RPN** — Risk Priority Number = S × O × D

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
    F02: [0.10, 0.90]
    F03: [0.13, 0.87]
    F04: [0.44, 0.44]
    F05: [0.44, 0.67]
    F06: [0.33, 0.22]
    F07: [0.22, 0.56]
    F08: [0.33, 0.89]
    F09: [0.22, 0.78]
    F10: [0.22, 0.44]
```

> Pontos no quadrante **Risco Alto** (alta severidade, baixa ocorrência): F01, F02, F03, F05, F07, F08, F09 — falhas graves mas com baixa probabilidade graças aos controles existentes.
> Ponto de **maior RPN**: F08 (216) — exclusão de dados sem garantia de remoção completa (impacto LGPD).
