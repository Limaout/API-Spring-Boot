# API de Gerenciamento de Clientes

Essa é uma API desenvolvida em **Java 21** com **Spring Boot** e **Maven**, para gerenciar clientes de forma simples e eficiente. O projeto permite criar, listar e gerenciar clientes em um banco de dados relacional (MySQL ou PostgreSQL).

## Tecnologias Utilizadas

- Java 21
- Spring Boot
- Maven
- MySQL ou PostgreSQL
- Git/GitHub

## Funcionalidades

- Criar clientes
- Listar clientes
- Atualizar clientes
- Deletar clientes

## Pré-requisitos

Antes de rodar a API, certifique-se de ter instalado:

- Java 21
- Maven
- Banco de dados MySQL ou PostgreSQL
- Git (opcional, para clonar o projeto)

## Como Rodar a Aplicação

1. Clone o repositório:
   ```bash
   git clone <URL do seu repositório>
Entre na pasta do projeto:

cd nome-da-pasta-do-projeto


Configure o banco de dados no application.properties ou application.yml:

spring.datasource.url=jdbc:mysql://localhost:3306/nome_do_banco
spring.datasource.username=seu_usuario
spring.datasource.password=sua_senha
spring.jpa.hibernate.ddl-auto=update


Rode a aplicação:

mvn spring-boot:run


A API estará disponível em:

http://localhost:8080

Endpoints Principais

GET /clientes → Lista todos os clientes

POST /clientes → Cria um novo cliente

PUT /clientes/{id} → Atualiza um cliente existente

DELETE /clientes/{id} → Deleta um cliente

Exemplo de Requisição POST
POST /clientes
{
"nome": "João",
"email": "joao@email.com",
"telefone": "11999999999"
}

Exemplo de Resposta
{
"id": 1,
"nome": "João",
"email": "joao@email.com",
"telefone": "11999999999"
}

Estrutura do Projeto
├── src
│   ├── main
│   │   ├── java
│   │   │   └── com.projeto.api
│   │   │       ├── controller
│   │   │       ├── model
│   │   │       ├── repository
│   │   │       └── service
│   │   └── resources
│   │       └── application.properties
├── pom.xml
└── README.md

Autor

Eliseu Lima Santana
GitHub:https://github.com/Limaout

Observações

Essa API é um projeto pessoal de estudo e serve como base para desenvolvimento de sistemas maiores. Ela está pronta para ser conectada a front-ends ou para servir como base de testes de API.
