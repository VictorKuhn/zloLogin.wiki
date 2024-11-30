# Diagramas do Modelo C4

Abaixo, segue os diagramas do modelo C4 desse frontend, pertinente ao fluxo dele.

## 1. Diagrama de Contexto

![diagrama c4-Diagrama de Contexto](https://github.com/user-attachments/assets/13bceb68-5abc-454f-b6cf-25a9d215bc10)

Este diagrama descreve o funcionamento do sistema ZLO Trackband (Frontend acessado pelo terceiro), que utiliza uma pulseira NFC para gerenciar informações de dependentes em situações de emergência:

1. **Pulseira do Dependente**: Contém um chip NFC com um link criptografado que armazena informações do dependente. Este link pode ser escaneado por terceiros para acessar os dados.

2. **Terceiro**: Pessoa que escaneia a pulseira para obter informações do dependente. Ao fazer isso, é direcionado ao sistema ZLO Trackband.

3. **ZLO Trackband (Frontend)**: Sistema que processa a leitura da pulseira, descriptografa os dados e os organiza para exibição. Ele também permite que o terceiro notifique o responsável ou acesse informações adicionais, conforme necessário.

4. **Firebase Cloud Messaging**: Serviço que envia notificações ao responsável quando a pulseira é escaneada, informando sobre a interação.

5. **Responsável**: Gerencia as informações do dependente e recebe notificações sobre interações feitas com a pulseira.

6. **Banco de Dados (AWS RDS)**: Centraliza todas as informações do dependente, disponibilizando-as ao sistema ZLO Trackband quando requisitadas.

O fluxo principal ocorre quando o terceiro escaneia a pulseira, acionando o sistema para processar os dados e por consequência notificar o responsável, o informando que o chip da pulseira de seu determinado dependente foi lida.

## 2. Diagrama de Container

![diagrama c4-Diagrama de Container](https://github.com/user-attachments/assets/f9ccbebc-336e-4210-b1af-cc88570f8629)

Este diagrama detalha a arquitetura dos componentes do sistema ZLO Trackband, que utiliza uma pulseira NFC para gerenciar informações de dependentes, permitindo acesso seguro e envio de notificações em situações de emergência. A seguir, estão os principais elementos do sistema e suas interações:

**Terceiro**
- **Tipo**: [External Person]
- Descrição: Pessoa responsável por escanear a pulseira NFC do dependente para acessar informações importantes.
- Interação: Escaneia a pulseira usando NFC e HTTPS, acessando a URL armazenada.

**Responsável**
- **Tipo**: [Person]
- Descrição: Gerencia as informações do dependente e recebe notificações sobre interações com a pulseira.
- Interação: Recebe notificações enviadas pelo sistema.

**Firebase Cloud Messaging**
- **Tipo**: [External Software System]
- Descrição: Serviço externo que envia notificações para o responsável quando a pulseira é escaneada.
- Interação: Detecta a interação do terceiro e dispara uma notificação para o responsável.

**Aplicação Web**
- **Tecnologia**: [Java, Spring Boot]
- Descrição: Encaminha as informações do dependente para a interface web acessada pelo terceiro.
- Interação: Processa os dados recebidos da API interna e os organiza para a interface web.

**Página Web**
- **Tecnologia**: [Javascript, React]
- Descrição: Interface acessível pelo terceiro após escanear a pulseira, exibindo as informações necessárias do dependente.
- Interação: Recebe informações processadas pela aplicação web e as exibe conforme o fluxo do terceiro.

**API Interna**
- **Tipo**: [Software System]
- Descrição: Responsável por fornecer as funcionalidades do sistema através de APIs JSON/HTTPS.
- Interação:
  - Faz requisições ao banco de dados para obter informações do dependente.
  - Envia os dados requisitados para a aplicação web.

**Banco de Dados (AWS RDS)**
- **Tecnologia**: [PostgreSQL v16]
- Descrição: Armazena todas as informações relacionadas aos dependentes e interações com a pulseira.
- Interação:
  - Responde às requisições da API interna.
  - Garante a persistência e segurança dos dados do sistema.

### Fluxo Principal
1. **Terceiro** escaneia a pulseira NFC, acessando a **URL armazenada**.
2. A **Aplicação Web** processa os dados e interage com a **API Interna** para requisitar as informações necessárias.
3. A **API Interna** consulta o **Banco de Dados** para obter as informações do dependente.
4. As informações são enviadas para a **Página Web**, que as exibe para o terceiro.
5. O **Firebase Cloud Messaging** notifica o **Responsável** sobre a interação.

## 3. Diagrama de Componente

![diagrama c4-Diagrama de Componente](https://github.com/user-attachments/assets/3e439713-89a3-4c26-8747-78ce305e4f42)

Este diagrama detalha os componentes internos do sistema ZLO Trackband (Frontend), destacando como os diferentes módulos colaboram para processar dados, enviar notificações e exibir informações aos usuários.

**Página Web**
- **Tecnologia**: [Javascript, React]
- **Descrição**: Interface acessível pelo terceiro para visualizar as informações do dependente.
- **Interação**:
  - Faz chamadas à API para obter informações necessárias via JSON/HTTPS.
  - Exibe as informações processadas para o terceiro.

**Controller de Decodificação**
- **Tecnologia**: [Spring Boot]
- **Descrição**: Responsável por decodificar a URL acessada pelo terceiro para extrair informações úteis.
- **Interação**:
  - Utiliza o **Componente de Segurança** para autorizar as requisições.
  - Realiza a leitura e escrita de dados no **Banco de Dados**.

**Componente de Segurança**
- **Tecnologia**: [Spring Bean]
- **Descrição**: Gera e valida tokens JWT para garantir a segurança das requisições.
- **Interação**:
  - Autoriza acessos temporários aos endpoints.
  - Protege a comunicação entre componentes e o banco de dados.

**Controller com Gatilho de Notificação**
- **Tecnologia**: [Javascript, Spring Bean]
- **Descrição**: Detecta quando o link da pulseira é acessado e aciona o envio de notificações.
- **Interação**:
  - Utiliza o **Componente de Notificação** para enviar alertas.
  - Notifica o responsável via Firebase Cloud Messaging.

**Componente de Notificação**
- **Tecnologia**: [Spring Bean]
- **Descrição**: Gera e envia notificações para os dispositivos dos responsáveis.
- **Interação**:
  - Utiliza o **Firebase Cloud Messaging** para entregar as notificações.

**Banco de Dados (AWS RDS)**
- **Tecnologia**: [PostgreSQL v16]
- **Descrição**: Centraliza as informações dos dependentes e as interações com as pulseiras.
- **Interação**:
  - Recebe consultas e atualizações do **Controller de Decodificação**.
  - Garante a persistência e integridade dos dados.

**Firebase Cloud Messaging**
- **Tecnologia**: [External Software System]
- **Descrição**: Serviço externo responsável por entregar notificações.
- **Interação**:
  - Recebe as solicitações do **Componente de Notificação** para envio.

### Fluxo Principal
1. O **Terceiro** acessa a **Página Web**, que faz chamadas à API para obter informações.
2. O **Controller de Decodificação** processa a URL e extrai os dados necessários.
3. O **Componente de Segurança** valida as requisições e autoriza o acesso.
4. O **Controller com Gatilho de Notificação** detecta a interação e aciona o **Componente de Notificação**.
5. O **Componente de Notificação** utiliza o **Firebase Cloud Messaging** para enviar notificações ao **Responsável**.
6. O **Banco de Dados** é consultado e atualizado conforme necessário.

## 4. Diagrama de Código

### Diagrama de Notificação

![idea64_6gRq6haqJE](https://github.com/user-attachments/assets/736b5022-fd9f-48c9-a5ed-adfb62cd1ac3)

Este diagrama detalha as relações entre os componentes e serviços responsáveis pelo armazenamento e manipulação de notificações no sistema. A estrutura apresentada segue o padrão de camadas, com handlers, services e controllers interagindo para atender às requisições.

## **Componentes e Relacionamentos**

### **Interfaces**
- **INotificationStorageRepository**
  - Define a interface para o repositório de armazenamento de notificações.
  - Implementada por `notificationStorageRepository`.

- **INotificationStorageService**
  - Define a interface para os serviços de armazenamento de notificações.
  - Implementada por `notificationStorageService`.

- **INotificationRequestService**
  - Define a interface para os serviços relacionados a requisições de notificações.
  - Implementada por `notificationRequestService`.

- **INotificationFacadeService**
  - Define a interface para os serviços que agregam múltiplas funcionalidades relacionadas a notificações.
  - Implementada por `notificationFacadeService`.

---

### **Classes e Componentes**
- **NotificationStorage**
  - Representa o modelo de dados de uma notificação armazenada.

- **NotificationRequest**
  - Modelo de dados usado para capturar informações de uma solicitação de notificação.

- **ServiceException**
  - Classe para encapsular exceções específicas de serviços.

---

### **Serviços**
- **NotificationStorageService**
  - Implementa `INotificationStorageService`.
  - Gerencia o armazenamento de notificações.
  - Depende de `notificationStorageRepository` para acessar dados.

- **NotificationRequestService**
  - Implementa `INotificationRequestService`.
  - Processa requisições de notificações.
  - Utiliza `MapperUtil` para transformar dados de entrada.
  - Depende de `notificationStorageService` para manipular notificações armazenadas.

- **NotificationFacadeService**
  - Implementa `INotificationFacadeService`.
  - Integra funcionalidades de armazenamento e requisições em uma camada unificada.

---

### **Handlers**
- **NotificationStorageHandler**
  - Atua como um middleware para operações de armazenamento.
  - Utiliza `NotificationStorageService` para realizar as ações necessárias.

- **NotificationRequestHandler**
  - Gerencia a execução de solicitações de notificações.
  - Trabalha junto ao `NotificationRequestService`.

- **NotificationFacadeHandler**
  - Centraliza as operações do sistema de notificações, usando `NotificationFacadeService`.

---

### **Controllers**
- **NotificationStorageController**
  - Expõe endpoints para operações de armazenamento.
  - Depende de `NotificationStorageHandler`.

- **NotificationRequestController**
  - Expõe endpoints para processar solicitações de notificações.
  - Depende de `NotificationRequestHandler`.

- **NotificationFacadeController**
  - Expõe endpoints para funcionalidades integradas de notificações.
  - Depende de `NotificationFacadeHandler`.

---

### **Outros Componentes**
- **MapperUtil**
  - Classe utilitária para conversão de objetos entre camadas.

- **StatusResponseViewModel<T>**
  - Modelo de resposta genérico para exibição de status.

---

### **Fluxo de Operações**
1. **Requisição de Notificação**
   - O `NotificationRequestController` recebe uma solicitação.
   - A requisição é processada pelo `NotificationRequestHandler` que utiliza o `NotificationRequestService`.
   - Dados de notificações são mapeados e armazenados através do `NotificationStorageService`.

2. **Armazenamento de Notificação**
   - O `NotificationStorageController` interage com o `NotificationStorageHandler` para manipular dados.
   - O `NotificationStorageHandler` delega ao `NotificationStorageService`, que acessa o repositório.

3. **Integração de Funcionalidades**
   - O `NotificationFacadeController` gerencia operações complexas utilizando o `NotificationFacadeHandler`, que interage com o `NotificationFacadeService`.
