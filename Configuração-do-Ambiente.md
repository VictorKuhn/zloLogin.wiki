
# Configuração do Ambiente

## Introdução
A configuração adequada do ambiente é essencial para garantir que o frontend opere de forma eficiente e segura, seja em um ambiente local para desenvolvimento ou em produção utilizando serviços como a AWS. Este guia detalha os pré-requisitos, a configuração do ambiente local e as etapas para subir o projeto.

---

## Pré-requisitos

1. **Node.js e NPM**:
   - Certifique-se de que o Node.js (versão 16 ou superior) está instalado no sistema.
   - O NPM será instalado automaticamente com o Node.js.
   - Verifique as versões com:
     ```bash
     node -v
     npm -v
     ```

2. **Git**:
   - Instale o Git para clonar o repositório do projeto.
   - Verifique a versão com:
     ```bash
     git --version
     ```

3. **Editor de Código**:
   - Recomendado: [Visual Studio Code](https://code.visualstudio.com/).

4. **AWS CLI (opcional)**:
   - Para deploy em produção na AWS, instale e configure a AWS CLI:
     ```bash
     aws configure
     ```

---

## Configuração do Ambiente Local

### 1. Clone o Repositório

No terminal, execute:
```bash
git clone <urlDoRepositorio>
```

Substitua `<urlDoRepositorio>` pela URL do repositório do frontend.

Entre no diretório do projeto:

```bash
cd <nomeDoDiretorio>
```

### 2. Instale as Dependências
Certifique-se de que o arquivo `package-lock.json` está no repositório. Para instalar as dependências, execute:

```javascript
npm install
```

### 3. Inicialize o Projeto
Para iniciar o ambiente de desenvolvimento, execute:
```bash
npm start
```

O projeto estará disponível em http://localhost:3000 por padrão.