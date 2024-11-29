
# Configuração do Ambiente

## Introdução
A configuração adequada do ambiente é essencial para garantir que o ZLO Login opere de forma eficiente e segura, seja em um ambiente local para desenvolvimento ou em produção utilizando a AWS. Esta seção detalha os pré-requisitos, configurações do `application.properties`, e os passos para iniciar o microserviço.

---

## Pré-requisitos

1. **Java 17**:
   - Certifique-se de que o Java 17 está instalado e configurado como padrão no sistema.
   - Verifique a versão do Java com:
     ```bash
     java -version
     ```

2. **Maven**:
   - O Maven é necessário para gerenciar as dependências do projeto.
   - Verifique a versão do Maven com:
     ```bash
     mvn -version
     ```

3. **Banco de Dados PostgreSQL**:
   - Instale o PostgreSQL na máquina local ou configure um banco remoto.
   - Crie um banco de dados com o nome `zloLogin`.

4. **Ferramentas de Envio de Requisições**:
   - Use softwares como Postman, Insomnia ou ferramentas de linha de comando como `curl` para testar os endpoints.

5. **AWS CLI (opcional)**:
   - Para configurações em produção, instale e configure a AWS CLI para gerenciar serviços na nuvem.

---

## Configurações do Arquivo `application.properties`

O arquivo `application.properties` é usado para configurar os principais parâmetros do microserviço. Ele pode ser encontrado no diretório `src/main/resources` do projeto.

Atualize os seguintes campos de acordo com o ambiente:

### 1. **Configuração do Banco de Dados**

```properties
spring.datasource.url=jdbc:postgresql://<urlDoBancoDeDadosPG>:5432/<nomeDoBanco>
spring.datasource.username=<usuarioDoBanco>
spring.datasource.password=<senhaDoBanco>
```

- **urlDoBancoDeDadosPG**: Endereço IP ou URL do banco (ex.: `localhost` ou URL fornecida pela AWS RDS).
- **nomeDoBanco**: Nome do banco de dados (ex.: `zloLogin`).
- **usuarioDoBanco**: Usuário PostgreSQL com permissões adequadas.
- **senhaDoBanco**: Senha do usuário.

### 2. **Configuração de E-mail SMTP (Recuperação de Senhas)**

```properties
spring.mail.username=<seuEmailSMTP>
spring.mail.password=<senhaGeradaAppSMTP>
spring.mail.host=smtp.gmail.com
spring.mail.port=587
spring.mail.protocol=smtp
spring.mail.properties.mail.smtp.auth=true
spring.mail.properties.mail.smtp.starttls.enable=true
```

- **seuEmailSMTP**: E-mail configurado para enviar notificações (recomenda-se uma conta dedicada ao serviço).
- **senhaGeradaAppSMTP**: Senha gerada para o aplicativo (em caso de Gmail, utilize a senha de app gerada pelo Google).

### 3. **Configuração do Frontend (Redefinição de Senha)**

```properties
app.frontend.url=http://<hostDoFrontEnd>:<portaDoHost>/reset-password
```

- **hostDoFrontEnd**: URL do frontend da aplicação.
- **portaDoHost**: Porta na qual o frontend está rodando (ex.: `3000` para React).

### 4. **Configuração do Servidor Local**

```properties
server.port=5000
```

- Altere a porta padrão do servidor Spring Boot caso necessário.

---

## Configurando o Ambiente Local

1. **Clone o Repositório**:
   - Use o comando:
     ```bash
     git clone <urlDoRepositorio>
     ```

2. **Configure o Banco de Dados**:
   - Crie o banco de dados `zloLogin` no PostgreSQL com o comando SQL:
     ```sql
     CREATE DATABASE zloLogin;
     ```

3. **Atualize o Arquivo `application.properties`**:
   - Configure o arquivo conforme as instruções acima.

4. **Execute o Projeto**:
   - No terminal, dentro do diretório do projeto, execute:
     ```bash
     mvn spring-boot:run
     ```

5. **Teste os Endpoints**:
   - Use o Postman ou outra ferramenta para enviar requisições aos endpoints listados na seção [Endpoints e Casos de Uso](./Endpoints-e-Casos-de-Uso).

## Testando o Microserviço

Após configurar o ambiente local ou de produção, teste os seguintes endpoints para garantir o funcionamento:

1. **Registro de Usuário**: `POST {HOST}/auth/register`
2. **Login de Usuário**: `POST {HOST}/auth/login`
3. **Recuperação de Senha**: `POST {HOST}/auth/forgot-password`

Use o Postman ou o Insomnia para validar os retornos e erros esperados.
