# 🎯 Diretrizes Estratégicas e Objetivos do Projeto

Este documento estabelece o direcionamento estratégico para o ciclo de desenvolvimento do **Sistema de Controle de Necessidades e Compras para Cuidados ao Idoso**, mapeando as metas de negócio e os indicadores técnicos associados às Histórias de Usuário (HDU) homologadas.

---

## 1. Objetivo Geral
Prover uma plataforma centralizada, segura e resiliente que automatize o gerenciamento do fluxo de suprimentos e necessidades de idosos assistidos, reduzindo o tempo de resposta operacional de cuidadores familiares e assegurando total conformidade com a privacidade de dados.

---

## 2. Objetivos Específicos e Métricas de Sucesso (Engenharia de Requisitos)

Para viabilizar o cumprimento do objetivo geral, o projeto segmenta-se em metas específicas diretamente vinculadas ao backlog técnico atual (totalizado em **47 Story Points**):

### 🔒 OE-01: Governança de Acesso e Segurança da Informação
*   **Descrição:** Garantir que o tráfego de dados e as ações operacionais sejam restritos a usuários devidamente autenticados, blindando as informações sensíveis dos assistidos.
*   **HDU Vinculadas:** US-001 (5 pts) e US-002 (3 pts).
*   **Indicador de Sucesso:** 100% dos endpoints operacionais protegidos por validação de sessão ativa, bloqueando acessos não autenticados e impondo políticas restritivas para senhas fracas ou nomes incompletos durante o cadastro.

### 👥 OE-02: Individualização e Contextualização do Cuidado
*   **Descrição:** Permitir a modelagem customizada da estrutura de suporte para múltiplos idosos por usuário de forma isolada e estruturada.
*   **HDU Vinculadas:** US-003 (5 pts) e US-004 (3 pts).
*   **Indicador de Sucesso:** Capacidade do sistema de correlacionar de forma íntegra categorias lógicas e perfis de idosos, disparando alertas automáticos de duplicidade na base de dados para evitar redundância de registros.

### 🛒 OE-03: Eficiência Operacional e Sincronismo no Fluxo de Compras
*   **Descrição:** Mitigar a assimetria de informação entre familiares através da centralização de demandas ativas com atualizações em tempo real.
*   **HDU Vinculadas:** US-005 (8 pts), US-006 (5 pts), US-007 (5 pts) e US-009 (3 pts).
*   **Indicador de Sucesso:** 
    *   Registro e carimbo de data/hora (Timestamp) gerados de forma 100% automatizada no cadastro e na conclusão de itens.
    *   Propagação de alterações de status de itens ("pendente" para "comprado" ou "excluído") refletida instantaneamente para múltiplos usuários simultâneos na mesma lista.

### 📊 OE-04: Rastreabilidade Auditável e Histórico de Consumo
*   **Descrição:** Estruturar um repositório histórico indexado para auditoria e consulta cronológica de suprimentos adquiridos anteriormente.
*   **HDU Vinculadas:** US-008 (5 pts).
*   **Indicador de Sucesso:** Disponibilização de filtros dinâmicos por ID de Idoso Assistido e ordenação cronológica decrescente (do mais recente para o mais antigo) sem degradação de performance na listagem de compras concluídas.

### ⚖️ OE-05: Conformidade Regulatória e Privacidade de Dados (LGPD)
*   **Descrição:** Disponibilizar mecanismos claros e definitivos para que o usuário exerça o direito ao esquecimento e à eliminação de seus dados.
*   **HDU Vinculadas:** US-010 (5 pts).
*   **Indicador de Sucesso:** Implementação de rotina de *Hard Delete* para expurgar permanentemente da base de dados todas as tabelas e relacionamentos associados à conta do usuário após dupla confirmação de credenciais (senha), rejeitando qualquer tentativa posterior de login com mensagem genérica de erro.

---

## 3. Matriz de Alinhamento Técnico (Metodologia SMART)

| Atributo | Alinhamento com o Backlog Atual |
| :--- | :--- |
| **S** - *Specific* | O escopo foca exclusivamente na dor do **familiar cuidador**, limitando-se aos módulos de Autenticação, Gestão, Compras, Histórico e LGPD. |
| **M** - *Measurable* | Sucesso quantificado pela homologação e entrega das 10 histórias planejadas, alcançando a meta de **47 pontos de esforço**. |
| **A** - *Achievable* | Cronograma e esforço realistas, sustentados por uma arquitetura que respeita estritamente a árvore de dependências das HDU (ex: US-005 depende de US-003 e US-004). |
| **R** - *Relevant* | Alta relevância social e operacional; ataca diretamente o problema de falha de comunicação na compra de insumos críticos para o cuidado a idosos. |
| **T** - *Time-bound* | Entrega indexada aos ritos de desenvolvimento definidos para o MVP (Mínimo Produto Viável) nas sprints do projeto. |