
# Diagramas do Sistema

## Introdução
Os diagramas abaixo detalham a arquitetura, o fluxo de funcionamento e as relações internas e externas do ZLO Login. Esses diagramas foram criados para facilitar o entendimento de como o microserviço opera e como ele se integra à plataforma ZLO.

---

## 1. Diagrama de Arquitetura
Este diagrama representa a visão geral da arquitetura do ZLO Login e sua interação com o client, que representa o fim de sua responsabilidade.

![image](https://github.com/user-attachments/assets/c6d8421f-1e4e-4115-8c94-21c34004c1f3)

---

## 2. Diagrama de entidades do Banco de dados:
Este diagrama representa a visão geral de entidades pertinentes a aplicação do microserviço de autenticação.

![image](https://github.com/user-attachments/assets/14b8cf79-1a84-4bab-9ca7-703a043c8edc)

---

## 3. Diagrama de Entidades Relacionadas - Visão Geral:
![visao_geral](https://github.com/user-attachments/assets/1b247c69-3e6e-42bd-866d-321efc53cc7d)

## 3.1 Diagrama de Entidades Relacionadas com Metodos e Propriedades - Visão Geral:
![diagram_method_props](https://github.com/user-attachments/assets/6d04772e-cf77-49d8-a9a3-9ead14ec642c)

---

## 4. Diagrama de Sequência
### Descrição
Este diagrama mostra o fluxo de execução de algumas das operações mais importantes, como autenticação do usuário e redefinição de senha com token JWT:
![diagrama_sequenciaAjustado](https://github.com/user-attachments/assets/9652d203-dfe3-4bdb-8214-08b721418940)