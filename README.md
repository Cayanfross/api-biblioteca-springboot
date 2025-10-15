# API de Biblioteca - Spring Boot

API RESTful para um sistema de gerenciamento de livros, desenvolvida para a residência de software Serratec.

## ▶️ Como Executar

1.  Clone este repositório.
2.  Abra o projeto em sua IDE.
3.  Execute a classe principal `BibliotecaApplication.java`.
4.  O servidor iniciará na porta `http://localhost:8080`.

## 📝 Endpoints para Teste

### Listar todos os livros
* **Método:** `GET`
* **URL:** `http://localhost:8080/livros`

### Inserir um novo livro
* **Método:** `POST`
* **URL:** `http://localhost:8080/livros`
* **Body (JSON):**
  ```json
  {
      "titulo": "O Guia do Mochileiro das Galáxias",
      "qtdPaginas": 208,
      "publicacao": {
          "autor": "Douglas Adams",
          "dataPublicacao": "1979-10-12",
          "editora": "Editora Arqueiro"
      }
  }
