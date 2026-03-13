## 1. Identificação dos Atributos Relevantes e Justificativa
### Para o escopo atual (MVP voltado à disciplina de Teste de Software), foram selecionados os seguintes atributos da ISO 25010 como prioritários:

* Adequação Funcional (Functional Suitability): É o pilar do projeto. O sistema precisa garantir que as funções de CRUD de itens e login operem corretamente para evitar que os familiares comprem produtos em duplicidade ou deixem faltar suprimentos.

* Usabilidade (Usability): O público-alvo inclui familiares de diversas faixas etárias e níveis de letramento digital. A interface deve ser intuitiva, clara e de fácil manuseio.

* Confiabilidade (Reliability): A aplicação deve ser capaz de manter os dados salvos e acessíveis sem perdas inesperadas de informação durante o uso diário.

* Segurança (Security): O sistema lida com o planejamento da família, logo, o acesso deve ser restrito a usuários autenticados para evitar modificações por pessoas não autorizadas.

* Manutenibilidade (Maintainability): Por ser um projeto acadêmico focado em testes, o código precisa ser legível, bem estruturado e fácil de ser testado, facilitando a adição de novos cenários de automação no futuro.

## 2. Índice Pretendido e Metas Quantitativas
### Abaixo estão os critérios mensuráveis e o índice pretendido (metas) que definem o sucesso da qualidade do projeto dentro do ambiente acadêmico:

**Adequação Funcional:**
* Métrica 1: Taxa de aprovação dos testes E2E (BDD/Selenium).

* Meta: 100% dos cenários .feature passando com sucesso.

* Métrica 2: Quantidade de defeitos críticos no CRUD.

* Meta: 0 (Zero) bugs impeditivos na criação, edição ou exclusão de itens.

**Usabilidade:**
* Métrica: Índice de boas práticas e acessibilidade visual.

* Meta: Score > 90 no Google Lighthouse (Categoria: Acessibilidade e Boas Práticas).

**Segurança:**
* Métrica: Validação de credenciais no Login.

* Meta: 100% de bloqueio de sucesso para tentativas de acesso sem credenciais válidas.

**Confiabilidade:**
* Métrica: Persistência correta dos dados locais.

* Meta: 100% de acerto na gravação e leitura de itens no localStorage após recarregar a página.

## 3. Metodologia para Validação do Índice Obtido
### Para garantir que as metas acima sejam atingidas, a seguinte metodologia será aplicada durante o desenvolvimento e entrega:

**Validação Funcional e de Segurança:**
* Ferramentas: Python, Selenium WebDriver e Behave.

* Procedimento: Execução contínua da suíte de testes E2E automatizados. Sempre que um novo incremento for feito, o comando behave tests/features será executado. A métrica será binária (Passou/Falhou) para os cenários descritos em Gherkin, validando desde o bloqueio de acessos indevidos até as regras de negócio do CRUD.

**Validação de Usabilidade:**
* Ferramentas: Google Lighthouse (integrado ao DevTools do navegador).

* Procedimento: Geração de relatórios estáticos da interface web rodando no Vite (React). A métrica utilizada será o Score de Acessibilidade, avaliando contraste de cores, legibilidade e tamanho de fontes, fatores essenciais para usuários mais velhos ou com dificuldade visual.

**Validação de Confiabilidade (Persistência):**
* Ferramentas: Testes manuais exploratórios e inspeção do Application Storage (DevTools).

* Procedimento: Cadastro de múltiplos itens de farmácia e mercado, fechamento da aba do navegador e reabertura para garantir que o estado do localStorage foi mantido intacto e renderizado corretamente na tela.

## 4. Validação da Qualidade em Cenário Profissional
### A arquitetura atual (Frontend local com armazenamento no navegador) atende perfeitamente aos propósitos do MVP educacional da disciplina. No entanto, em um cenário real e comercial, as seguintes práticas de medição e validação, inviáveis no momento, seriam implementadas:

* Segurança (Testes de Penetração e Autenticação Robusta): No mercado, o login mockado seria substituído por uma API robusta com tokens JWT ou OAuth. A validação seria feita utilizando ferramentas como OWASP ZAP ou Burp Suite para realizar varreduras de vulnerabilidades (SQL Injection, XSS) e validar a criptografia da comunicação (HTTPS).

* Usabilidade (Escala SUS e Testes A/B): A usabilidade não seria medida apenas por ferramentas automatizadas, mas sim pela experiência humana. Seriam aplicados questionários SUS (System Usability Scale) com membros das famílias, além de entrevistas e testes A/B com o público-alvo real (idosos e cuidadores) para coletar índices qualitativos de satisfação.

* Confiabilidade e Desempenho (Testes de Carga): O sistema utilizaria um banco de dados real em nuvem em vez do localStorage. A validação envolveria testes de estresse e carga utilizando ferramentas como K6 ou JMeter para medir o tempo de resposta do servidor sob o acesso simultâneo de centenas de famílias. Também seria implementado monitoramento contínuo (ex: Datadog) para medir o Uptime.

* Manutenibilidade (Análise Estática em CI/CD): Em uma esteira de entrega contínua, seria utilizado o SonarQube integrado ao repositório para medir a dívida técnica, duplicação de código e cobertura de testes unitários (ex: Jest para os componentes React), bloqueando deploys que não atingissem níveis aceitáveis de qualidade.