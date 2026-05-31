# Relatório de Execução — Interface Cadastrar Conta de Usuário

## Funcionalidade testada

Tela de Cadastro de Usuário — `http://localhost:5173`

## Ambiente de testes

| Item | Valor |
|------|-------|
| Ferramenta | Robot Framework |
| Biblioteca | Selenium (Keywords.py customizado) |
| Navegador | Google Chrome |
| Ambiente | Local (localhost) |
| Data de execução | 31/05/2026 |

## Arquivo do teste

[tests/robot/us01/us01_cadastrar_usuario.robot](../blob/main/tests/robot/us01/us01_cadastrar_usuario.robot)

## Casos de Teste e Resultados

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
|--------------|-------------------|-----------------|--------|
| CT-01-01 — Cadastro realizado com sucesso | Mensagem de sucesso + redirecionamento | Mensagem de sucesso + redirecionamento | ✅ Aprovado |
| CT-01-02 — Nome incompleto | "Informe nome e sobrenome" | "Informe nome e sobrenome" | ✅ Aprovado |
| CT-01-03 — E-mail inválido | "E-mail inválido" | "E-mail inválido" | ✅ Aprovado |
| CT-01-04 — Senha fraca | Mensagem de critérios de senha | Mensagem de critérios de senha | ✅ Aprovado |
| CT-01-05 — E-mail já cadastrado | "E-mail já cadastrado" | "E-mail já cadastrado" | ✅ Aprovado |

## Arquivos de evidência

| Arquivo | Descrição | Link |
|---------|-----------|------|
| report.html | Resumo executivo da execução | [Abrir report.html](../blob/main/tests/robot/us01/report.html) |
| log.html | Log detalhado da execução | [Abrir log.html](../blob/main/tests/robot/us01/log.html) |
| output.xml | Resultado bruto da execução | [Abrir output.xml](../blob/main/tests/robot/us01/output.xml) |

## Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|-----------------|-----------|------------|
| 5 | 5 | 0 |

## Conclusão

Todos os casos de teste da tela de cadastro de usuário foram executados com sucesso. O sistema apresentou comportamento conforme esperado em todos os cenários validados.
