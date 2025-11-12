# Alura Books Server

Este é um servidor de API Node.js de exemplo para o projeto Alura Books. Ele fornece endpoints para gerenciar livros e uma lista de favoritos.

## Tecnologias Utilizadas

- Node.js
- Express

## Como Executar

1.  Clone o repositório:
    ```bash
    git clone https://github.com/CaueChieratto/alura-books-server
    ```
2.  Instale as dependências:
    ```bash
    npm install
    ```
3.  Inicie o servidor (com `nodemon` para auto-reload):
    ```bash
    npm run dev
    ```
    O servidor estará disponível em `http://localhost:8000`.

## Rotas da API

### Livros (`/livros`)

- `GET /livros`
  Retorna uma lista de todos os livros disponíveis.

- `GET /livros/:id`
  Retorna um único livro com base no `id`.

- `POST /livros`
  Adiciona um novo livro ao catálogo. Requer um corpo (body) JSON:

  ```json
  {
    "id": "4",
    "nome": "O Hobbit"
  }
  ```

- `PATCH /livros/:id`
  Modifica um livro existente com base no `id`. Requer um corpo (body) JSON com os campos a serem alterados.

- `DELETE /livros/:id`
  Remove um livro do catálogo com base no `id`.

### Favoritos (`/favoritos`)

- `GET /favoritos`
  Retorna uma lista de todos os livros marcados como favoritos.

- `POST /favoritos/:id`
  Adiciona um livro à lista de favoritos usando o `id` do livro.

- `DELETE /favoritos/:id`
  Remove um livro da lista de favoritos usando o `id` do livro.
