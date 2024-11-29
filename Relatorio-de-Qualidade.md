
# Relatório de Qualidade

## Introdução

O ZLO Login foi desenvolvido com um forte compromisso com a qualidade do código, segurança e manutenibilidade. Para isso, foram utilizados métodos e ferramentas de validação, como o SonarQube, e práticas modernas de desenvolvimento, garantindo que o microserviço seja eficiente, seguro e escalável.

Este relatório apresenta evidências da qualidade do código, incluindo métricas de bugs, vulnerabilidades, cobertura de testes e exemplos de boas práticas.

---

## Métricas de Qualidade (SonarQube)

O SonarQube foi utilizado para avaliar a qualidade do código em vários aspectos:

### 1. **Quality Gate Status**
- **Indicador**: [![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project=VictorKuhn_zloLogin&metric=alert_status)](https://sonarcloud.io/summary/new_code?id=VictorKuhn_zloLogin)
- **Descrição**: O projeto cumpre os requisitos mínimos de qualidade, com nenhum problema crítico pendente.

### 2. **Avaliação de Segurança**
- **Indicador**: [![Security Rating](https://sonarcloud.io/api/project_badges/measure?project=VictorKuhn_zloLogin&metric=security_rating)](https://sonarcloud.io/summary/new_code?id=VictorKuhn_zloLogin)
- **Descrição**: O código está classificado como altamente seguro, sem vulnerabilidades conhecidas.

### 3. **Vulnerabilidades**
- **Indicador**: [![Vulnerabilities](https://sonarcloud.io/api/project_badges/measure?project=VictorKuhn_zloLogin&metric=vulnerabilities)](https://sonarcloud.io/summary/new_code?id=VictorKuhn_zloLogin)
- **Descrição**: Não foram detectadas vulnerabilidades no projeto.

### 4. **Manutenibilidade**
- **Indicador**: [![Maintainability Rating](https://sonarcloud.io/api/project_badges/measure?project=VictorKuhn_zloLogin&metric=sqale_rating)](https://sonarcloud.io/summary/new_code?id=VictorKuhn_zloLogin)
- **Descrição**: O projeto apresenta um código de fácil manutenção, com baixa complexidade e alto índice de reaproveitamento.

### 5. **Bugs**
- **Indicador de Bugs**: [![Bugs](https://sonarcloud.io/api/project_badges/measure?project=VictorKuhn_zloLogin&metric=bugs)](https://sonarcloud.io/summary/new_code?id=VictorKuhn_zloLogin)
- **Descrição**: Foram corrigidos todos os bugs detectados, garantindo alta confiabilidade.

---

## Cobertura de Testes

### 1. **Relatório de Cobertura**
- **Indicador**: Utilizado Jacoco para code coverage.
- **Objetivo**: Garantir que todos os cenários críticos (fluxos de autenticação, recuperação de senha, etc.) estejam testados.

Evidência:
![image](https://github.com/user-attachments/assets/d343543e-b18f-4cf1-8be9-cf2db1cd2c9c)

### 2. **Exemplo de Teste**
- **Classe Testada**: `VagaController`
- **Caso de Teste**:
  - Cenário: Registro de um novo usuário com sucesso.
  - Resultado: `200 OK`

**Exemplo de Código**:
```java
@Test
void shouldRegisterUserSuccessfully() {
    UserDTO userDTO = new UserDTO("user@example.com", "password123", "CUIDADOR");
    ResponseEntity<?> response = controller.registerUser(userDTO);

    assertEquals(HttpStatus.OK, response.getStatusCode());
    assertNotNull(response.getBody());
}
```

---

## Padrões de Projeto Aplicados

1. **Single Responsibility Principle (SRP)**:
   - Cada classe foi projetada para cumprir uma única responsabilidade.
   - Exemplo: `UserService` gerencia toda a lógica de autenticação.

2. **Inversão de Controle (IoC)**:
   - Implementado com **Spring Dependency Injection**, facilitando a troca de componentes.

3. **Factory Design Pattern**:
   - Aplicado na criação de tokens JWT, encapsulando a lógica de geração e validação.

---

## Boas Práticas de Código

1. **Código Modular**:
   - As responsabilidades são separadas em camadas:
     - `Controller`: Responsável pela comunicação com o cliente.
     - `Service`: Lógica de negócios.
     - `Repository`: Comunicação com o banco de dados.

2. **Comentários e Documentação**:
   - Métodos importantes possuem comentários claros, facilitando a manutenção.

3. **Linters e Prettiers**:
   - O código foi formatado seguindo padrões de qualidade, utilizando **Checkstyle**.

---

## Benefícios Técnicos

1. **Redução de Riscos**:
   - Vulnerabilidades identificadas e mitigadas durante o desenvolvimento.
2. **Facilidade de Manutenção**:
   - Código limpo e organizado, com modularidade para futuras atualizações.
3. **Alta Confiabilidade**:
   - Garantida pelos altos índices de cobertura de testes e relatórios de auditoria.

---

## Evidências

1. **Capturas de Tela do SonarQube**:

   - Visão geral da confiabilidade:

![image](https://github.com/user-attachments/assets/6b296e6a-2bed-4afc-863b-f2831475b116)

   - Visão geral de segurança:

![image](https://github.com/user-attachments/assets/6c93b014-4724-492e-a093-1aec5e4247d5)

   - Visão geral da manutenibilidade

![image](https://github.com/user-attachments/assets/a492da8b-814b-4852-9931-96d54f44a691)

   - Issues

![image](https://github.com/user-attachments/assets/c1c19dcc-93f1-411e-b1b5-4a360078c582)

2. **Relatórios de Cobertura de Testes**:

![image](https://github.com/user-attachments/assets/a698bc08-0cf1-4463-b0a1-6ff71aac6ddd)

---

## Conclusão

O ZLO Login não só atende aos requisitos funcionais da aplicação como também se destaca pela qualidade técnica, segurança e manutenibilidade. A utilização de ferramentas como SonarQube e a aplicação de boas práticas de desenvolvimento garantem que o microserviço seja confiável, escalável e preparado para evoluir conforme a plataforma ZLO cresce.
