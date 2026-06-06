# Regras de Negócio (R&N)

## Premissas

- O acesso ao sistema é restrito a familiares cadastrados, mediante autenticação com e-mail e senha.
- O sistema utiliza banco de dados SQLite para persistência de dados, gerenciado via Prisma ORM.
- Existem dois perfis de usuário: **FAMILIA** (padrão) e **ADMIN**.
- O usuário administrador é criado via seeder e não pode ser criado pela tela de cadastro comum.

---

## Restrições

- Campos obrigatórios não podem ser enviados em branco.
- O sistema deve validar e-mail e senha antes de permitir o acesso.
- O acesso é bloqueado para credenciais inválidas, com exibição de mensagem genérica.
- Apenas usuários com perfil ADMIN podem gerenciar categorias e idosos.
- A exclusão de conta é permanente e irreversível.

---

## Regras de Negócio por Domínio

### RN01 — Autenticação e Controle de Acesso

- **RN01.1:** O login exige e-mail e senha preenchidos; campos vazios bloqueiam o envio.
- **RN01.2:** Credenciais inválidas retornam mensagem de erro genérica, sem indicar qual campo está incorreto (prevenção de enumeração de usuários).
- **RN01.3:** A sessão é controlada via token JWT com tempo de expiração configurável.
- **RN01.4:** Ao expirar a sessão, o sistema exige novo login para acessar funcionalidades protegidas.
- **RN01.5:** Rotas protegidas retornam HTTP 401 para requisições sem token ou com token inválido.
- **RN01.6:** Rotas exclusivas de ADMIN retornam HTTP 403 para usuários com perfil FAMILIA.

---

### RN02 — Usuários e Perfis

- **RN02.1:** O cadastro exige nome completo (mínimo nome e sobrenome), e-mail válido e senha.
- **RN02.2:** A senha deve atender aos critérios mínimos de segurança definidos pelo sistema.
- **RN02.3:** O e-mail deve ser único; tentativas de cadastro com e-mail já existente são bloqueadas.
- **RN02.4:** O perfil padrão ao cadastrar um novo usuário é **FAMILIA**.
- **RN02.5:** Após o cadastro bem-sucedido, o usuário é redirecionado para a tela de login.

---

### RN03 — Categorias de Item

- **RN03.1:** Somente usuários com perfil **ADMIN** podem cadastrar e excluir categorias.
- **RN03.2:** O nome da categoria é obrigatório.
- **RN03.3:** Não é permitido cadastrar duas categorias com o mesmo nome.
- **RN03.4:** As categorias ficam disponíveis para seleção no cadastro de itens de compra.

---

### RN04 — Idosos Assistidos

- **RN04.1:** Somente usuários com perfil **ADMIN** podem cadastrar e gerenciar idosos.
- **RN04.2:** O nome do idoso é obrigatório.
- **RN04.3:** O sistema alerta sobre possível duplicidade ao cadastrar um idoso com dados semelhantes.

---

### RN05 — Itens de Compra

- **RN05.1:** O nome do item é obrigatório ao cadastrar.
- **RN05.2:** O item deve ser associado a um idoso assistido e a uma categoria.
- **RN05.3:** A data e o horário do cadastro são registrados automaticamente pelo sistema.
- **RN05.4:** O status inicial de todo item cadastrado é **Pendente**.
- **RN05.5:** Um item só pode ser excluído pelo usuário autenticado; a lista é atualizada imediatamente.

---

### RN06 — Histórico de Compras

- **RN06.1:** Ao marcar um item como comprado, o sistema registra o usuário responsável e a data/hora da conclusão.
- **RN06.2:** Itens comprados são removidos da lista de pendentes e passam a integrar o histórico.
- **RN06.3:** O histórico pode ser filtrado por idoso.
- **RN06.4:** Os registros do histórico são exibidos em ordem cronológica decrescente (mais recente primeiro).

---

### RN07 — Exclusão de Conta (LGPD)

- **RN07.1:** O usuário pode solicitar a exclusão permanente de sua conta e todos os dados associados.
- **RN07.2:** Antes de confirmar a exclusão, o sistema exibe aviso destacando que a ação é irreversível.
- **RN07.3:** A exclusão exige confirmação mediante digitação da senha atual do usuário.
- **RN07.4:** Após a exclusão, todos os dados do usuário são removidos permanentemente do banco de dados.
- **RN07.5:** O acesso com as credenciais excluídas é bloqueado imediatamente após a exclusão.
