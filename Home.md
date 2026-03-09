🛒 Sistema de Controle de Necessidades e Compras (Cuidado ao Idoso)
Projeto desenvolvido para a disciplina de Teste de Software. O sistema consiste em uma aplicação para que familiares gerenciem listas de compras de mercado e farmácia para um ente querido idoso, servindo como base para a aplicação de testes automatizados e manuais.

Execução do projeto (como rodar)
Este repositório possui uma aplicação frontend em React + Vite e um backend em NestJS.

1) Subir o Frontend (Terminal 1)
Acesse a pasta do app: cd tela-compras

Instale as dependências: npm install

Suba o servidor de desenvolvimento: npm run dev

2) Subir o Backend (Terminal 2) - Novo
Acesse a pasta da API: cd back_end/lista-compras-api

Instale as dependências: npm install

Inicie o servidor: npm run start:dev

O servidor rodará em: http://localhost:3000

1. Concepção e Escopo Atual
Objetivo Geral: Desenvolver um software básico para auxiliar famílias no controle, registro e divisão de compras de itens de necessidade diária para idosos.

Objetivos Específicos:

Centralizar a lista de itens faltantes.

Evitar compras duplicadas por diferentes membros da família.

Manter um histórico básico do que já foi adquirido.

Escopo Reduzido: Foco no MVP para a disciplina de Teste de Software (Login e CRUD de itens).

2. Regras de Negócio (R&N)
Premissas:

O acesso é restrito a familiares através de login.

Persistência de Dados: O sistema utiliza um banco de dados relacional (SQLite) gerenciado via TypeORM no backend, garantindo que as informações sejam salvas permanentemente.
Restrições:

O nome de um item não pode ficar em branco ao ser cadastrado.

O sistema deve validar se e-mail e senha foram preenchidos no login.

O acesso é bloqueado para credenciais inválidas.

3. Histórias de Usuário (HdU)
HdU 01 - Login de Familiar: Quero entrar no sistema com usuário e senha para restringir o acesso.

HdU 02 - Cadastro de Novo Item: Quero adicionar um novo item na lista para que outros familiares saibam o que falta.

HdU 03 - Atualização de Status: Quero marcar um item como "Comprado" para evitar gastos em duplicidade.

4. Requisitos e Critérios de Aceitação (BDD / Gherkin)
(Mantidos os cenários de teste de Login e Cadastro de Itens conforme documentação inicial).

5. Automação de Testes
Os cenários acima servem de base para a automação utilizando Selenium com Python, validando o fluxo de ponta a ponta (E2E).

6. Atualizações Técnicas (Desenvolvimento do Banco)
Banco de Dados: Implementação do SQLite (database.sqlite) integrado ao NestJS.

ORM: Configuração do TypeORM para mapeamento das tabelas.

Entidades: Criação da entidade Usuario com campos de controle (ID, Nome, CPF, Senha, Perfil Admin, Limite de Gastos e Restrições Médicas).

Segurança: Arquivo de banco local configurado no .gitignore para evitar conflitos no repositório.

