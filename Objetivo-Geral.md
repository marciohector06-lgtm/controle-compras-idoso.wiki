# Objetivo Geral

## Descrição

Desenvolver uma aplicação web centralizada para que familiares cuidadores possam gerenciar, de forma colaborativa, as listas de compras de itens de mercado e farmácia destinados ao cuidado de idosos assistidos. O sistema serve também como ambiente prático para aplicação, documentação e automação de testes de software na disciplina de Teste de Software.

## Contexto do Projeto

- **Disciplina:** Teste de Software
- **Stack técnica:** React + Vite (frontend) · NestJS + Prisma + SQLite (backend)
- **Perfis de usuário:** FAMILIA (padrão) e ADMIN
- **Autenticação:** JWT com controle de acesso por perfil

## Objetivos Principais

- Centralizar a lista de itens faltantes para o idoso
- Evitar compras duplicadas por diferentes membros da família
- Manter histórico auditável de suprimentos adquiridos
- Servir como base para testes automatizados (Robot Framework) e de API (Postman)

## Escopo do MVP

Foco nas funcionalidades essenciais: cadastro de usuários, login, cadastro de idosos e categorias (ADMIN), gerenciamento de itens de compra, histórico e exclusão de conta (LGPD).