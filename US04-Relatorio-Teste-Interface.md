# Relatório de Execução — Interface Cadastrar Categoria de Item

## Funcionalidade testada

Tela de Gerenciar Categorias — `http://localhost:5173` (Painel Admin)

## Ambiente de testes

| Item | Valor |
|------|-------|
| Ferramenta | Robot Framework |
| Biblioteca | Selenium (Keywords_us04.py customizado) |
| Navegador | Google Chrome |
| Ambiente | Local (localhost) |
| Data de execução | 31/05/2026 |

## Arquivo do teste

[tests/robot/us04/us04_cadastrar_categoria.robot](../blob/main/tests/robot/us04/us04_cadastrar_categoria.robot)

## Casos de Teste e Resultados

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
|--------------|-------------------|-----------------|--------|
| CT-04-01 — Categoria cadastrada com sucesso | Categoria aparece na lista | Categoria aparece na lista | ✅ Aprovado |
| CT-04-02 — Campo obrigatório vazio | "O nome da categoria é obrigatório" | "O nome da categoria é obrigatório" | ✅ Aprovado |
| CT-04-03 — Categoria duplicada | "Esta categoria já existe" | "Esta categoria já existe" | ✅ Aprovado |

## Arquivos de evidência

| Arquivo | Descrição | Link |
|---------|-----------|------|
| report.html | Resumo executivo da execução | [Abrir report.html](../blob/main/tests/robot/us04/report.html) |
| log.html | Log detalhado da execução | [Abrir log.html](../blob/main/tests/robot/us04/log.html) |
| output.xml | Resultado bruto da execução | [Abrir output.xml](../blob/main/tests/robot/us04/output.xml) |

## Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|-----------------|-----------|------------|
| 3 | 3 | 0 |

## Conclusão

Todos os casos de teste da tela de gerenciamento de categorias foram executados com sucesso. O sistema apresentou comportamento conforme esperado em todos os cenários validados.
