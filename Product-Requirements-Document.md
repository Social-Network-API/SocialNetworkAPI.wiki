
## **Project Name**: Social Network API

## **Version**: 1.0

### **Introduction**
This document outlines the functional and non-functional requirements for the development of a RESTful API for a social network platform. The API will provide core functionality for user management, post creation, comments, and likes.

### **Objective**
To build a RESTful API that allows clients to perform CRUD (Create, Read, Update, Delete) operations on user profiles, posts, comments, and likes through well-defined HTTP endpoints.

### **Scope**
The API will cover functionality required for a basic social network. Users will be able to manage profiles, create and interact with posts, leave comments, and "like" content.

---
## **Functional Requirements**

Aquí tienes un ejemplo de cada uno de los endpoints que mencionaste, mostrando la estructura esperada para las solicitudes y respuestas:

### **1. User Management**

- **POST** `/users` - Crear un nuevo perfil de usuario.
  - **Request** (JSON):
    ```json
    {
      "name": "John Doe",
      "email": "john@example.com",
      "password": "securePassword123"
    }
    ```
  - **Response** (201 Created):
    ```json
    {
      "userId": "12345",
      "name": "John Doe",
      "email": "john@example.com",
      "createdAt": "2024-09-22T12:00:00Z"
    }
    ```

- **GET** `/users/{userId}` - Obtener perfil de usuario por ID.
  - **Request**: `/users/12345`
  - **Response** (200 OK):
    ```json
    {
      "userId": "12345",
      "name": "John Doe",
      "email": "john@example.com",
      "profilePicture": "https://example.com/profile.jpg",
      "createdAt": "2024-09-22T12:00:00Z"
    }
    ```

- **PUT** `/users/{userId}` - Actualizar perfil de usuario.
  - **Request**: `/users/12345`
    ```json
    {
      "name": "Johnathan Doe",
      "profilePicture": "https://example.com/newprofile.jpg",
      "password": "newSecurePassword456"
    }
    ```
  - **Response** (200 OK):
    ```json
    {
      "userId": "12345",
      "name": "Johnathan Doe",
      "profilePicture": "https://example.com/newprofile.jpg"
    }
    ```

- **DELETE** `/users/{userId}` - Eliminar perfil de usuario.
  - **Request**: `/users/12345`
  - **Response** (204 No Content):
    ```json
    {
      "message": "User deleted successfully."
    }
    ```

- **POST** `/login` - Iniciar sesión.
  - **Request** (JSON):
    ```json
    {
      "email": "john@example.com",
      "password": "securePassword123"
    }
    ```
  - **Response** (200 OK):
    ```json
    {
      "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
    }
    ```

- **POST** `/logout` - Cerrar sesión.
  - **Request**:
    ```json
    {
      "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
    }
    ```
  - **Response** (200 OK):
    ```json
    {
      "message": "Logged out successfully."
    }
    ```

- **POST** `/register/google` - Registro usando OAuth 2.0 (Google).
  - **Request** (JSON):
    ```json
    {
      "googleToken": "ya29.a0ARrdaM..."
    }
    ```
  - **Response** (201 Created):
    ```json
    {
      "userId": "54321",
      "name": "Jane Smith",
      "email": "jane@gmail.com"
    }
    ```

- **PUT** `/users/{userId}/profile` - Editar perfil (incluye imagen).
  - **Request**: `/users/12345/profile`
    ```json
    {
      "name": "John Doe",
      "profilePicture": "https://example.com/profile-pic.jpg"
    }
    ```
  - **Response** (200 OK):
    ```json
    {
      "userId": "12345",
      "name": "John Doe",
      "profilePicture": "https://example.com/profile-pic.jpg"
    }
    ```

- **POST** `/forgot-password` - Enviar código para cambio de contraseña.
  - **Request** (JSON):
    ```json
    {
      "email": "john@example.com"
    }
    ```
  - **Response** (200 OK):
    ```json
    {
      "message": "Password reset code sent to john@example.com."
    }
    ```

---

### **2. Post Management**

- **POST** `/posts` - Crear un nuevo post.
  - **Request** (JSON):
    ```json
    {
      "userId": "12345",
      "content": "My first post!",
      "imageUrl": "https://example.com/image.jpg"
    }
    ```
  - **Response** (201 Created):
    ```json
    {
      "postId": "67890",
      "userId": "12345",
      "content": "My first post!",
      "imageUrl": "https://example.com/image.jpg",
      "createdAt": "2024-09-22T12:00:00Z"
    }
    ```

- **GET** `/posts/{postId}` - Obtener un post por ID.
  - **Request**: `/posts/67890`
  - **Response** (200 OK):
    ```json
    {
      "postId": "67890",
      "userId": "12345",
      "content": "My first post!",
      "imageUrl": "https://example.com/image.jpg",
      "createdAt": "2024-09-22T12:00:00Z"
    }
    ```

- **PUT** `/posts/{postId}` - Actualizar un post (solo el dueño).
  - **Request**: `/posts/67890`
    ```json
    {
      "content": "My updated post!",
      "imageUrl": "https://example.com/new-image.jpg"
    }
    ```
  - **Response** (200 OK):
    ```json
    {
      "postId": "67890",
      "content": "My updated post!",
      "imageUrl": "https://example.com/new-image.jpg"
    }
    ```

- **DELETE** `/posts/{postId}` - Eliminar un post (solo el dueño).
  - **Request**: `/posts/67890`
  - **Response** (204 No Content):
    ```json
    {
      "message": "Post deleted successfully."
    }
    ```

- **GET** `/users/{userId}/posts` - Obtener todos los posts de un usuario.
  - **Request**: `/users/12345/posts`
  - **Response** (200 OK):
    ```json
    [
      {
        "postId": "67890",
        "content": "My first post!"
      },
      {
        "postId": "67891",
        "content": "Another post!"
      }
    ]
    ```

- **GET** `/home` - Ver posts de amigos y del propio usuario.
  - **Response** (200 OK):
    ```json
    [
      {
        "postId": "67890",
        "content": "Post from friend!"
      },
      {
        "postId": "67892",
        "content": "My post!"
      }
    ]
    ```

---

### **3. Comment Management**

- **POST** `/posts/{postId}/comments` - Crear un comentario en un post.
  - **Request**: `/posts/67890/comments`
    ```json
    {
      "userId": "54321",
      "content": "Great post!"
    }
    ```
  - **Response** (201 Created):
    ```json
    {
      "commentId": "98765",
      "postId": "67890",
      "userId": "54321",
      "content": "Great post!",
      "createdAt": "2024-09-22T12:30:00Z"
    }
    ```

- **GET** `/posts/{postId}/comments` - Obtener todos los comentarios de un post.
  - **Request**: `/posts/67890/comments`
  - **Response** (200 OK):
    ```json
    [
      {
        "commentId": "98765",
        "content": "Great post!",
        "userId": "54321"
      },
      {
        "commentId": "98766",
        "content": "Interesting post!",
        "userId": "65432"
      }
    ]
    ```

- **PUT** `/comments/{commentId}` - Actualizar un comentario (solo el autor).
  - **Request**: `/comments/98765`
    ```json
    {
      "content": "Really great post!"
    }
    ```
  - **Response** (200 OK):
    ```json
    {
      "commentId": "98765",
      "content": "Really great post!"
    }
    ```

- **DELETE** `/comments/{commentId}` - Eliminar un comentario.
  - **Request**: `/comments/98765`
  - **Response** (204 No Content):
    ```json
    {
      "message": "Comment deleted successfully."
    }
    ```

---

### **4. Like Management**

- **POST** `/posts/{postId}/likes` - Dar like a un post.
  - **Request**: `/posts/67890/likes`
    ```json
    {
      "userId": "54321"
    }
    ```

  - **Response** (201 Created):
    ```json
    {
      "likeId": "11111",
      "postId": "67890",
      "userId": "54321"
    }
    ```

- **DELETE** `/posts/{postId}/likes` - Quitar el like de un post.
  - **Request**: `/posts/67890/likes`
    ```json
    {
      "userId": "54321"
    }
    ```
  - **Response** (204 No Content):
    ```json
    {
      "message": "Like removed."
    }
    ```

- **GET** `/posts/{postId}/likes` - Obtener todos los likes de un post.
  - **Request**: `/posts/67890/likes`
  - **Response** (200 OK):
    ```json
    [
      {
        "userId": "54321"
      },
      {
        "userId": "65432"
      }
    ]
    ```

- **GET** `/users/{userId}/likes` - Ver todos los posts en los que el usuario ha dado like.
  - **Request**: `/users/54321/likes`
  - **Response** (200 OK):
    ```json
    [
      {
        "postId": "67890"
      },
      {
        "postId": "67892"
      }
    ]
    ```




---

### **6. Friends Management**

- **POST** `/users/{userId}/follow` - seguir a un usuario.
  - **Request**:
    ```json
       {
           "followerId": "54321"
        }
    ```

  - **Response** (201 Created):
    ```json
       {
          "message": "User followed successfully."
       }
    ```

- **DELETE** `/users/{userId}/unfollow` - dejar de seguir a un usuario.
  - **Request**: 
    ```json
     {
         "followerId": "54321"
     }
    ```
  - **Response** (204 No Content):
    ```json
     {
       "message": "User unfollowed successfully."
     }
    ```

- **GET** `/users/{userId}/friends` - obtener la lista de amigos de un usuario.
  - **Request**: 
  - **Response** (200 OK):
    ```json
    [
       {
         "userId": "12345",
         "name": "John Doe"
       },
       {
        "userId": "67890",
        "name": "Jane Smith"
       }
     ]

    ```

- **GET** `/users/{userId}/likes` - Ver todos los posts en los que el usuario ha dado like.
  - **Request**: `/users/54321/likes`
  - **Response** (200 OK):
    ```json
    [
      {
        "postId": "67890"
      },
      {
        "postId": "67892"
      }
    ]
    ```
---

### **6. Additional Features**

- **GET** `/search?query={text}` - Buscar usuarios y posts.
  - **Request**: `/search?query=John`
  - **Response** (200 OK):
    ```json
    {
      "users": [
        {
          "userId": "12345",
          "name": "John Doe"
        }
      ],
      "posts": [
        {
          "postId": "67890",
          "content": "My first post!"
        }
      ]
    }
    ```


## **Tech stack**
Backend:

- Languages: Java

Frameworks: Sprint Boot

Database:

- PostgresSQL 
- Nota: Redundancia de datos, actualizar el diagra con eso, problema: hay un cuello de botella, al tener muchos usuarios y todos los servicios mandan a db, y para evitar saturacion de db, tendremos que replicar db, cosa que si un servicio cae, no interfiere en otro.

Endpoint Testing: 

- Postman, y Insomnia

Development Tools:

- IDE/Code Editor: Visual Studio, intelliJ IDEA

Version Control: Git, GitHub

API Documentation: Swagger UI 

