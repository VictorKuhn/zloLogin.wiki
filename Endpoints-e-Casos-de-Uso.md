# Endpoints e Casos de Uso

## Introdução
Os endpoints do ZLO Login foram projetados para fornecer funcionalidades de autenticação robustas e atender aos casos de uso específicos dos diferentes tipos de usuários. Esta seção detalha cada endpoint, o fluxo de uso associado, exemplos de requisições e as respostas esperadas. 

---

## Lista de Endpoints

### 1. Registro de Usuário
- **Endpoint**: `POST {HOST}/auth/register`
- **Descrição**: Este endpoint permite registrar um novo usuário na plataforma.
- **Casos de Uso**:
  - Criar contas para novos cuidadores ou responsáveis.
  - Vincular permissões de acordo com a ROLE escolhida.

**Exemplo de Requisição**:
```json
{
  "email": "usuario@exemplo.com",
  "password": "senha123",
  "role": "RESPONSÁVEL"
}
```

**Resposta**:
- **200 OK**: Usuário criado com sucesso.
- **Erros**:
  - **409 Conflict**: Usuário já existe.
  - **400 Bad Request**: Dados inválidos ou ausentes.

---

### 2. Login de Usuário
- **Endpoint**: `POST {HOST}/auth/login`
- **Descrição**: Autentica o usuário e retorna um token JWT para acesso seguro.
- **Casos de Uso**:
  - Permitir login de cuidadores, responsáveis ou administradores.
  - Gerar tokens com base na ROLE do usuário.

**Exemplo de Requisição**:
```json
{
  "email": "usuario@exemplo.com",
  "password": "senha123"
}
```

**Resposta**:
- **200 OK**: Token JWT gerado com sucesso.
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```
- **Erros**:
  - **403 Forbidden**: Credenciais inválidas.
  - **400 Bad Request**: Formato da requisição incorreto.

---

### 3. Dashboard por Role
- **Endpoint**: `GET {HOST}/api/{role}/dashboard`
- **Descrição**: Garante acesso a áreas restritas com base na ROLE do usuário.
- **Casos de Uso**:
  - Garantir que cuidadores tenham acesso apenas às suas funcionalidades.
  - Bloquear acessos não autorizados a dashboards de outros perfis.

**Exemplo de Requisição**:
- **Cabeçalho**:
  ```text
  Authorization: Bearer <seu-token-jwt>
  ```
- **Resposta**:
  - **200 OK**: Bem-vindo ao dashboard.
  - **403 Forbidden**: Acesso negado.

---

### 4. Recuperação de Senha
- **Endpoint**: `POST {HOST}/auth/forgot-password`
- **Descrição**: Envia um e-mail para redefinição de senha com um link contendo um token JWT temporário.
- **Casos de Uso**:
  - Garantir que usuários possam recuperar suas contas de forma segura.

**Exemplo de Requisição**:
```json
{
  "email": "usuario@exemplo.com"
}
```

**Resposta**:
- **200 OK**: E-mail enviado com sucesso.
- **Erros**:
  - **404 Not Found**: E-mail não registrado.

---

### 5. Redefinição de Senha
- **Endpoint**: `POST {HOST}/auth/reset-password`
- **Descrição**: Redefine a senha do usuário com base no token JWT recebido.
- **Casos de Uso**:
  - Permitir redefinição de senha após esquecer ou querer atualizar credenciais.

**Exemplo de Requisição**:
```json
{
  "token": "jwtTokenValido",
  "newPassword": "novaSenha123"
}
```

**Resposta**:
- **200 OK**: Senha redefinida com sucesso.
- **403 Forbidden**: Token JWT inválido ou expirado.

---

### 6. Criação de Usuário Temporário
- **Endpoint**: `POST {HOST}/auth/temp-user`
- **Descrição**: Gera um token JWT temporário para acessos rápidos e descartáveis.
- **Casos de Uso**:
  - Permitir acessos temporários para ajuda pontual de dependentes.
  - Registrar logs de acessos temporários para auditoria.

**Exemplo de Requisição**:
```json
{
  "email": "tempuser@exemplo.com",
  "phoneNumber": "5547999999999"
}
```

**Resposta**:
- **200 OK**: Token JWT gerado com sucesso.
- **400 Bad Request**: Dados inválidos.

---

## Casos de Uso Principais

1. **Registro de Usuário**:
   - Cenário: Um administrador deseja cadastrar novos cuidadores na plataforma.
   - Fluxo: O administrador faz a solicitação via endpoint `POST /auth/register`, recebendo uma confirmação da criação.

2. **Autenticação e Controle de Acesso**:
   - Cenário: Um cuidador faz login para acessar funcionalidades específicas.
   - Fluxo: O cuidador envia uma requisição ao endpoint `POST /auth/login` e utiliza o token JWT para acessar seu dashboard no `GET /api/cuidadores/dashboard`.

3. **Recuperação de Senha**:
   - Cenário: Um responsável esqueceu a senha e deseja recuperá-la.
   - Fluxo: O responsável usa o endpoint `POST /auth/forgot-password`, redefinindo a senha através do link enviado por e-mail.
