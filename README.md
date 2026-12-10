# Web Services com Spring Boot e JPA / Hibernate

![Java](https://img.shields.io/badge/Java-047857?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-10B981?style=for-the-badge&logo=springboot&logoColor=white)
![Spring Data JPA](https://img.shields.io/badge/Spring_Data_JPA-065F46?style=for-the-badge&logo=spring&logoColor=white)
![H2 Database](https://img.shields.io/badge/H2_Database-1E40AF?style=for-the-badge&logo=h2&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)

Este repositório contém uma API RESTful desenvolvida como parte do Curso Java Completo, focando nos fundamentos e na arquitetura de aplicações back-end modernas.

## 🎯 Objetivos do Projeto

O foco principal deste projeto é implementar um e-commerce básico para treinar as seguintes habilidades práticas:

* Criar um projeto Spring Boot Java.
* Implementar e mapear um modelo de domínio complexo (Relacionamentos 1:N, N:N, etc.).
* Estruturar o sistema seguindo as melhores práticas de camadas lógicas: Resource (Controladores), Service e Repository.
* Configurar um banco de dados de teste em memória (H2) e povoá-lo com dados iniciais (Database Seeding).
* Implementar operações completas de CRUD (Create, Retrieve, Update, Delete).
* Desenvolver um tratamento de exceções personalizado e elegante para a API.

## 🛠️ Tecnologias e Ferramentas Utilizadas

* **Java & Spring Boot**
* **JPA / Hibernate**
* **Maven** (Gerenciamento de dependências)
* **Banco de Dados H2** (Perfil de Teste)
* **MySQL** (Perfil de Desenvolvimento/Produção)
* **Postman** (Testes de requisições HTTP)

## 🏗️ Modelo de Domínio

A aplicação foi modelada em torno das seguintes entidades de negócios:
* **User** (Usuário)
* **Order** (Pedido) e **OrderItem** (Item de Pedido)
* **Product** (Produto) e **Category** (Categoria)
* **Payment** (Pagamento)
* **OrderStatus** (Status do Pedido - Enum)

## 📡 Principais Endpoints

| Recurso | Métodos HTTP | Rota Base | Descrição |
| :--- | :--- | :--- | :--- |
| **Users** | `GET`, `POST`, `PUT`, `DELETE` | `/users` | Consulta, cadastro, atualização e remoção de usuários (`/{id}`) |
| **Orders** | `GET` | `/orders` | Listagem de pedidos e busca por ID (`/{id}`) |
| **Products** | `GET` | `/products` | Listagem de produtos e busca por ID (`/{id}`) |
| **Categories** | `GET` | `/categories` | Listagem de categorias e busca por ID (`/{id}`) |

## 💻 Como Executar Localmente

1. **Clone o repositório:**
   ```bash
   git clone https://github.com/Gabrielvitori/workshop-springboot-jpa.git
   cd workshop-springboot-jpa
   ```

2. **Execute a aplicação com Maven Wrapper:**
   ```bash
   ./mvnw spring-boot:run
   ```
   *(No Windows PowerShell/CMD, utilize `.\mvnw.cmd spring-boot:run`.)*

3. **Acesse a API e o Console H2:**
   - API REST disponível em: `http://localhost:8080` (ex.: `http://localhost:8080/users`, `/orders`, `/products`, `/categories`)
   - Console H2 (perfil `test`): `http://localhost:8080/h2-console`

## 👨‍💻 Créditos

Projeto construído acompanhando as aulas do Prof. Dr. Nelio Alves (devsuperior.com.br).
