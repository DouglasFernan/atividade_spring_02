# API REST de Produtos em Memória

## 📝 Descrição

Este projeto é uma API RESTful simples para um Cadastro de Produtos (CRUD - Create, Read, Update, Delete), desenvolvida como parte de uma atividade acadêmica. A API permite gerenciar produtos, mas **não utiliza um banco de dados**. Todos os dados são armazenados e manipulados em uma lista em memória, sendo reiniciados toda vez que a aplicação é interrompida.

O objetivo principal é demonstrar os conceitos fundamentais da criação de uma API com **Spring Boot**, focando na camada de `Controller` e no uso de `ResponseEntity` para retornar os status HTTP adequados.

## 🛠️ Tecnologias Utilizadas

- **Java 17** (ou superior)
- **Spring Boot**
- **Spring Web**
- **Maven** para gerenciamento de dependências

## ✨ Funcionalidades

- **Criar** um novo produto.
- **Listar** todos os produtos cadastrados.
- **Buscar** um produto específico pelo seu ID.
- **Atualizar** os dados de um produto existente.
- **Deletar** um produto pelo seu ID.
- **Filtrar** produtos pelo nome.

## 🚀 Como Executar o Projeto

1.  **Pré-requisitos:**
    -   Ter o [JDK](https://www.oracle.com/br/java/technologies/downloads/) (Java Development Kit) versão 17 ou superior instalado.
    -   Ter o [Apache Maven](https://maven.apache.org/download.cgi) instalado.
    -   Um Cliente de API como [Postman](https://www.postman.com/downloads/) ou [Insomnia](https://insomnia.rest/download) para testar os endpoints.

2.  **Clonando o repositório:**
    ```bash
    git clone https://github.com/DouglasFernan/atividade_spring_02
    entre na pasta do projeto
    ```

3.  **Executando a aplicação:**
    Abra um terminal na raiz do projeto e execute o seguinte comando Maven:
    ```bash
    ./mvnw spring-boot:run
    ```
    A aplicação estará disponível em `http://localhost:8080`.

## 📡 Endpoints da API

A URL base para todos os endpoints é `/produtos`.

| Método HTTP | Endpoint                       | Descrição                                 | Corpo da Requisição (Exemplo)                                    | Resposta de Sucesso            |
| :---------- | :----------------------------- | :---------------------------------------- | :--------------------------------------------------------------- | :----------------------------- |
| `GET`       | `/`                            | Lista todos os produtos.                  | N/A                                                              | `200 OK` + Lista de produtos   |
| `GET`       | `/{id}`                        | Busca um produto pelo ID.                 | N/A                                                              | `200 OK` + Dados do produto    |
| `GET`       | `/search?nome={nome-do-produto}` | Filtra os produtos pelo nome.             | N/A                                                              | `200 OK` + Lista de produtos   |
| `POST`      | `/`                            | Adiciona um novo produto.                 | `{ "nome": "Teclado", "preco": 150.0, "quantidade": 20 }`        | `201 Created` + Novo produto   |
| `PUT`       | `/{id}`                        | Atualiza um produto existente.            | `{ "nome": "Teclado Mecânico", "preco": 250.0, "quantidade": 15 }` | `200 OK` + Produto atualizado  |
| `DELETE`    | `/{id}`                        | Remove um produto pelo ID.                | N/A                                                              | `204 No Content`               |

---
**Observação sobre os Status de Erro:**
- Se um `ID` não for encontrado em uma busca, atualização ou deleção, a API retornará o status **`404 Not Found`**.

## 👨‍💻 Autor

Douglas Fernandes