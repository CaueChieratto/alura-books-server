# 📘 Node.js: API de Livros com Express

Projeto desenvolvido durante o curso da Alura com o objetivo de construir uma API RESTful utilizando Node.js e Express, simulando o backend da aplicação Alura Books. A aplicação utiliza um arquivo `.json` como armazenamento de dados, manipulando requisições HTTP para operações de CRUD em uma coleção de livros.

## 🔧 Funcionalidades

- Listagem de todos os livros
- Busca de um livro por ID
- Criação de um novo livro
- Atualização parcial de um livro
- Remoção de um livro por ID

## 📁 Estrutura do Projeto

```
alura-books/
├── index.js                 # Inicializa o servidor e define o endpoint principal
├── livros.json              # Base de dados simulada (formato JSON)
├── package.json             # Metadados e dependências do projeto
├── rotas/
│   └── livro.js             # Define as rotas relacionadas aos livros
├── controladores/
│   └── livros.js            # Controladores responsáveis pelas regras de negócio
├── servicos/
│   └── livros.js            # Camada de serviços para leitura e escrita no arquivo JSON
```

## ✔️ Tecnologias Utilizadas

- **Node.js**
- **Express 5**
- **nodemon**
- **fs** (File System)
- **Postman** (para testar requisições HTTP)
- API RESTful

## 📚 Curso Concluído

### 📘 Node.js: continue seu projeto full stack criando uma API com Express

**Duração:** 8 horas  
**Período:** 02/08/2025  
🔗 [Certificado](https://cursos.alura.com.br/certificate/5aefc73b-6907-4474-bb94-3392aa105551)

**Tópicos abordados:**

- Iniciando o 1º projeto
- Criando as primeiras rotas
- JSON para armazenar dados
- Parâmetros nas requisições
- Lidando com erros

---
