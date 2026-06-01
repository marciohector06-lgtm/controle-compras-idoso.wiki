# Implementação no Postman — Cadastrar Conta de Usuário

## Endpoint

`POST http://localhost:3000/usuario`

## Arquivo da coleção

[US01-Cadastrar-Usuario.postman_collection.json](../blob/main/tests/postman/US01-Cadastrar-Usuario.postman_collection.json)

Importe o arquivo acima no Postman via **File → Import**.

A imagem abaixo representa o resultado do teste, pois não consegui exportar o resultado do runner pois o postman restringiu o recurso para assinaturas pagas, porém o link acima contém a coleção utilizada para o teste e também contém os scripts do teste.

<img width="1919" height="1033" alt="foto_teste_us01" src="https://github.com/user-attachments/assets/22484b06-a21a-468d-ab92-659f3da98fe7" />

## Configuração

| Chave | Valor |
|-------|-------|
| Content-Type | application/json |
| Autenticação | Não aplicável |

---

## CT01 — Cadastro com dados válidos

### Body (Request)

```json
{
  "nome": "Caio Caetano",
  "email": "caio.test@example.com",
  "senha": "Abc123!"
}
```

### Tests (aba Tests do Postman)

```javascript
pm.test("Status code deve ser 201", function () {
    pm.response.to.have.status(201);
});

pm.test("Resposta deve conter o e-mail cadastrado", function () {
    var json = pm.response.json();
    pm.expect(json.email).to.eql("caio.test@example.com");
});

pm.test("Senha não deve aparecer na resposta", function () {
    var json = pm.response.json();
    pm.expect(json).to.not.have.property("senha");
});
```

---

## CT02 — E-mail em formato inválido

### Body (Request)

```json
{
  "nome": "Caio Caetano",
  "email": "emailinvalido",
  "senha": "Abc123!"
}
```

### Tests (aba Tests do Postman)

```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Resposta deve indicar erro de validação de e-mail", function () {
    var json = pm.response.json();
    pm.expect(json.statusCode).to.eql(400);
    pm.expect(JSON.stringify(json.message)).to.include("email");
});
```

---

## CT03 — E-mail já cadastrado

**Pré-condição:** executar CT01 antes.

### Body (Request)

```json
{
  "nome": "Maria Silva",
  "email": "caio.test@example.com",
  "senha": "Abc123!"
}
```

### Tests (aba Tests do Postman)

```javascript
pm.test("Status code deve ser 409", function () {
    pm.response.to.have.status(409);
});

pm.test("Mensagem deve indicar e-mail já cadastrado", function () {
    var json = pm.response.json();
    pm.expect(json.message).to.eql("E-mail já cadastrado");
});
```
