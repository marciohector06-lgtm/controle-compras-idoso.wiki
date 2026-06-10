## 1. Identificação dos Atributos Relevantes e Justificativa
### Para o escopo atual (MVP voltado à disciplina de Teste de Software), foram selecionados os seguintes atributos da ISO 25010 como prioritários:

* **Adequação Funcional (Functional Suitability):** É o pilar do projeto. O sistema precisa garantir que as funções de CRUD de suprimentos e o login operem corretamente.

* **Segurança (Security):** O sistema lida com o planejamento da família e dados do idoso, logo, o acesso deve ser restrito a usuários autenticados (Token JWT).

* **Eficiência de Desempenho (Performance Efficiency):** A API deve responder rapidamente, sem travamentos, mesmo que vários familiares acessem a lista simultaneamente.

* **Confiabilidade (Reliability):** O back-end precisa ser estável, com cobertura de código validada para prever falhas antes que cheguem ao usuário.

* **Usabilidade (Usability):** O público-alvo inclui familiares de diversas faixas etárias. A interface React deve ser intuitiva e clara.

## 2. Índice Pretendido e Metas Quantitativas
### Abaixo estão os critérios mensuráveis e o índice pretendido (metas) que definem o sucesso da qualidade do projeto:

### Adequação Funcional:

* **Métrica:** Taxa de aprovação dos testes End-to-End (E2E).

* **Meta:** 100% dos fluxos críticos passando no Cypress sem bugs impeditivos.

### Segurança:

* **Métrica:** Validação de credenciais e proteção de rotas da API.

* **Meta:** 100% de bloqueio (Retorno 401 Unauthorized) para tentativas de acesso sem token válido.

### Eficiência de Desempenho:

* **Métrica:** Tempo de resposta (Latência) e Requisições por Segundo sob carga.

* **Meta:** API suportar 50 acessos simultâneos mantendo a latência média abaixo de 100ms.

### Confiabilidade:

* **Métrica:** Porcentagem de Cobertura de Código (Code Coverage) na API NestJS.

* **Meta:** Atingir cobertura inicial nos controladores principais, mapeando o que precisa ser testado no futuro.

## 3. Metodologia para Validação do Índice Obtido
### Para garantir que as metas acima sejam atingidas, a seguinte metodologia foi aplicada:

### Validação Funcional e de Segurança:

* **Ferramentas:** Cypress.

* **Procedimento:** Execução de suíte automatizada validando os critérios de aceitação no front-end e injetando requisições sem credenciais na API para validar o bloqueio de segurança.

### Validação de Desempenho:

* **Ferramentas:** Autocannon (via Node.js).

* **Procedimento:** Simulação de 50 conexões simultâneas (carga) batendo na rota principal da API por 10 segundos. O sistema obteve sucesso absoluto, registrando uma latência média de 3.49 ms e processando mais de 12.000 requisições por segundo.

### Validação de Confiabilidade:

* **Ferramentas:** Jest e Istanbul (Coverage).

* **Procedimento:** Execução de testes unitários no back-end (NestJS). A análise gerou a tabela de cobertura revelando 100% de linhas testadas nos Controladores principais e indicando os pontos de melhoria nas Entidades.

### Validação de Usabilidade:

* **Ferramentas:** Pontuação Lighthouse.

* **Procedimento:** Geração de relatórios estáticos da interface web, avaliando contraste e legibilidade para os familiares.

* **Meta:** ≥ 90/100

## 4. Validação da Qualidade em Cenário Profissional
### A arquitetura atual atende perfeitamente aos propósitos do MVP educacional. No entanto, em um cenário real e comercial, as seguintes práticas seriam implementadas:

* **Segurança e Pentest:** A validação seria expandida utilizando ferramentas como OWASP ZAP ou Burp Suite para realizar varreduras de vulnerabilidades avançadas (SQL Injection, XSS) nas rotas do NestJS.

* **Desempenho em Nuvem Distribuída:** Em vez de usar Autocannon localmente, utilizaríamos o Apache JMeter ou Grafana k6 em instâncias de nuvem (ex: AWS EC2) para simular o tráfego de usuários vindos de diferentes regiões geográficas, testando o balanceador de carga da clínica.

* **Confiabilidade via CI/CD:** A esteira de entrega contínua utilizaria GitHub Actions integrado ao SonarQube. Os deploys para produção seriam bloqueados automaticamente se a cobertura do Jest caísse abaixo de 80% ou se o Cypress detectasse falhas visuais.

* **Usabilidade com Usuários Reais:** Aplicação de questionários SUS (System Usability Scale) e testes A/B com os próprios idosos e cuidadores para coletar índices qualitativos, indo além das ferramentas automatizadas