# PE03 - Login de Usuário

## Objetivo

Validar o comportamento do login com credenciais válidas e inválidas.

## Requisito Relacionado

R06 – Login realizado com sucesso.
R07 – Senha incorreta deve ser rejeitada.

## Partições de Equivalência

### Classe Válida

Usuário e senha corretos.

Exemplos:

- joao@email.com / Senha123

Resultado esperado: login realizado.

### Classe Inválida

Usuário ou senha incorretos.

Exemplos:

- joao@email.com / senhaerrada
- usuarioinexistente@email.com

Resultado esperado: login rejeitado.

## Casos de Teste

| Caso | Entrada | Classe | Resultado Esperado |
|--------|--------|--------|--------|
| CT17 | Usuário e senha válidos | Válida | Aceito |
| CT18 | Senha incorreta | Inválida | Rejeitado |