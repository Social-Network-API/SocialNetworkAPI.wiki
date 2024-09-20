# **Product Requirements Document (PRD)**

## **Project Name**: Social Network API

## **Version**: 1.0

### **Introduction**
This document outlines the functional and non-functional requirements for the development of a RESTful API for a social network platform. The API will provide core functionality for user management, post creation, comments, and likes.

### **Objective**
To build a RESTful API that allows clients to perform CRUD (Create, Read, Update, Delete) operations on user profiles, posts, comments, and likes through well-defined HTTP endpoints.

### **Scope**
The API will cover functionality required for a basic social network. Users will be able to manage profiles, create and interact with posts, leave comments, and "like" content.

---
# ------- POR DEFINIRSE
## **Functional Requirements**

### **1. User Management**
- **Description**: Allows users to create, update, and delete their profiles, as well as retrieve user information.
- **Endpoints**:
  - **POST** `/users`: Create a new user profile.
  - **GET** `/users/{userId}`: Retrieve user profile by ID.
  - **PUT** `/users/{userId}`: Update user profile.
  - **DELETE** `/users/{userId}`: Delete user profile.

-- falta el login y logout
-- Proceso de registro: name, email, y password. 
-- Registro de google, smtp OAth OAuth 2.0
-- falta endpoint en editar perfil

### **2. Post Management**
- **Description**: Provides CRUD operations for user-generated content (posts).
- **Endpoints**:
  - **POST** `/posts`: Create a new post. -- El que creo el post puede eliminar el post
  - **GET** `/posts/{postId}`: Retrieve a post by ID.
  - **PUT** `/posts/{postId}`: Update a post.
  - **DELETE** `/posts/{postId}`: Delete a post.
  - **GET** `/users/{userId}/posts`: Retrieve all posts by a specific user.

### **3. Comment Management**
- **Description**: Allows users to comment on posts and manage their comments.
- **Endpoints**:
  - **POST** `/posts/{postId}/comments`: Create a new comment on a post.
  - **GET** `/posts/{postId}/comments`: Retrieve all comments on a post.
  - **PUT** `/comments/{commentId}`: Update a comment. 
  - **DELETE** `/comments/{commentId}`: Delete a comment. -- El dueño del post puede eliminar comentarios.

### **4. Like Management**
- **Description**: Enables users to "like" or "unlike" posts.
- **Endpoints**:
  - **POST** `/posts/{postId}/likes`: Like a post.
  - **DELETE** `/posts/{postId}/likes`: Unlike a post.
  - **GET** `/posts/{postId}/likes`: Retrieve all likes for a post.

---

## **Tech stack**
Backend:

- Languages: Java

Frameworks: Sprint Boot

Database:

- Json o PostgresSQL
- Redundancia de datos, actualizar el diagra con eso, problema: hay un cuello de botella, al tener muchos usuarios y todos los servicios mandan a db, y para evitar saturacion de db, tendremos que replicar db, cosa que si un servicio cae, no interfiere en otro.
- endpoint del buscador 
- endpoint del compatir mi post.

Endpoint Testing: 

- Postman, y Insomnia

Development Tools:

- IDE/Code Editor: Visual Studio, JetBrains Rider

Version Control: Git, GitHub

API Documentation: Swagger UI (por ver)


### Justification:

- **Compatibility with REST APIs**: .NET 8 allows for easy creation of RESTful APIs, supporting all HTTP methods and common data formats such as JSON.
- **Rich Ecosystem**: C# and .NET have a vast ecosystem of libraries and tools that facilitate the integration of advanced functionalities. Example: Entity Framework Core: data access that facilitates interaction with databases, allowing CRUD operations to be performed in a simple and secure manner.

---

### Requisitos:

- Registro de usuarios - se esta pensando en JWT ya que es un estandar para manejar la autenticacion y autorizacion.
- Ver perfil
- buscar usuarios
- todas las validaciones : 
   - email
   - mandar un codigo si desea cambiar password
- Aplicacion - froend:
  Razones para elegir React:

- Ecosistema rico: Tiene un ecosistema amplio con muchas bibliotecas complementarias, como React Router para la gestión de rutas.
- Facilidad de integración: Se integra bien con otras bibliotecas y frameworks, lo que te permite combinarlo con tu backend en .NET.