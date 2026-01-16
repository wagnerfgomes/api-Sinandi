# Sinandi API

![Sinandi API](https://img.shields.io/badge/version-1.0.0-blue)
![Status](https://img.shields.io/badge/status-development-orange)

Este é um projeto acadêmico que implementa uma API com o objetivo de gerar insights para o governo sobre a dependência de internet no país.

---

## 🚀 Visão Geral

A **Sinandi API** foi projetada como uma solução para analisar e fornecer dados relevantes sobre o impacto e a dependência do acesso à internet em diversos contextos nacionais, permitindo gerar insights estratégicos para formulação de políticas públicas.

Isso é feito por meio do consumo de dados externos, tratamento das informações e fornecimento através da API para análise e relatórios.

---

## 📁 Estrutura do Projeto

- **`src/`**: Contém o código principal da aplicação.
- **`prisma/`**: Estrutura e configurações para gerenciamento do banco de dados.
- **`package.json`**: Dependências e scripts do projeto.
- **`tsconfig.json`**: Configurações do TypeScript.

A estrutura é baseada em práticas modernas de desenvolvimento e organização limpa do código.

---

## 🛠️ Tecnologias Utilizadas

As principais tecnologias usadas são:

- **Node.js**: Ambiente de execução JavaScript.
- **Prisma**: ORM moderno em TypeScript.
- **PNPM**: Gerenciador de pacotes rápido e eficiente.
- **TypeScript**: Superset do JavaScript para desenvolvimento tipado.

---

## 🚀 Configuração do Ambiente

### Pré-requisitos

Antes de iniciar, você precisará ter instalado em sua máquina as seguintes ferramentas:

- [Node.js](https://nodejs.org/)
- [PNPM](https://pnpm.io/)
- Banco de dados compatível (configurável via `.env.exemple`).

### Instalação

1. Clone o repositório:
   ```bash
   git clone https://github.com/wagnerfgomes/api-Sinandi.git
   ```
2. Instale as dependências usando PNPM:
   ```bash
   pnpm install
   ```
3. Configure as variáveis de ambiente copiando o exemplo `.env.exemple`:
   ```bash
   cp .env.exemple .env
   ```

---

## 🤖 Uso

Para iniciar o servidor de desenvolvimento, execute:

```bash
pnpm dev
```

## 📜 Licença

Este projeto está sob a licença **MIT**.

---

> Feito com ❤️ por [wagnerfgomes](https://github.com/wagnerfgomes)