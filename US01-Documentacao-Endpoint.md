# Documentação da API — Cadastrar Conta de Usuário

## Endpoint

`POST /usuario`

## Descrição

Registra um novo usuário no sistema. Não requer autenticação.

## Requisição

### Headers

| Chave | Valor |
|-------|-------|
| Content-Type | application/json |

### Autenticação

Não aplicável — endpoint público.

### Body

```json
{
  "nome": "string",
  "email": "string",
  "senha": "string"
}
```

| Campo | Tipo | Obrigatório | Validação |
|-------|------|-------------|-----------|
| nome | string | Sim | Não pode ser vazio |
| email | string | Sim | Deve ser e-mail válido e único |
| senha | string | Sim | Não pode ser vazia |

## Respostas

### 201 — Criado com sucesso

```json
{
  "id": 1,
  "nome": "Caio Caetano",
  "email": "caio.test@example.com",
  "perfil": "FAMILIA"
}
```

### 400 — Dados inválidos

```json
{
  "statusCode": 400,
  "message": ["email must be an email"],
  "error": "Bad Request"
}
```

### 409 — E-mail já cadastrado

```json
{
  "statusCode": 409,
  "message": "E-mail já cadastrado",
  "error": "Conflict"
}
```

## Base URL

`http://localhost:3000`
