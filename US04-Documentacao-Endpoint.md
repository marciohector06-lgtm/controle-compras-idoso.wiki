# Documentação da API — Cadastrar Categoria de Item

## Endpoint

`POST /categorias`

## Descrição

Registra uma nova categoria de itens. Requer autenticação com perfil **ADMIN**.

## Requisição

### Headers

| Chave | Valor |
|-------|-------|
| Content-Type | application/json |
| Authorization | Bearer `{token}` |

### Autenticação

Token JWT com perfil `ADMIN`. Obtenha via `POST /auth/login`.

### Body

```json
{
  "nome": "string"
}
```

| Campo | Tipo | Obrigatório | Validação |
|-------|------|-------------|-----------|
| nome | string | Sim | Não pode ser vazio |

## Respostas

### 201 — Criado com sucesso

```json
{
  "id": 1,
  "nome": "Higiene Pessoal"
}
```

### 400 — Nome vazio

```json
{
  "statusCode": 400,
  "message": ["É necessário informar o nome da categoria"],
  "error": "Bad Request"
}
```

### 401 — Sem autenticação

```json
{
  "statusCode": 401,
  "message": "Unauthorized"
}
```

### 403 — Perfil sem permissão

```json
{
  "statusCode": 403,
  "message": "Forbidden resource",
  "error": "Forbidden"
}
```

## Base URL

`http://localhost:3000`
