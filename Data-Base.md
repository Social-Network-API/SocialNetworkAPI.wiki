## Tablas Principales

### 1. Tabla `users`
Almacena la información de los usuarios registrados en la red social.

| Columna         | Tipo              | Restricciones                              |
|------------------|-------------------|--------------------------------------------|
| user_id          | UUID              | PK, Identificador único del usuario       |
| name             | VARCHAR           | Nombre completo del usuario                |
| email            | VARCHAR           | UNIQUE, Correo electrónico único          |
| password         | VARCHAR           | Contraseña encriptada                     |
| profile_picture   | VARCHAR           | URL de la imagen de perfil                |
| created_at      | TIMESTAMP         | Fecha de creación de la cuenta            |
| updated_at      | TIMESTAMP         | Fecha de última actualización de la cuenta |

### 2. Tabla `posts`
Almacena la información de las publicaciones hechas por los usuarios.

| Columna         | Tipo              | Restricciones                               |
|------------------|-------------------|---------------------------------------------|
| post_id          | UUID              | PK, Identificador único del post            |
| user_id          | UUID              | FK, Referencias a `users`                  |
| content          | TEXT              | Contenido del post                          |
| image_url        | VARCHAR           | URL de la imagen adjunta al post (si la hay) |
| created_at      | TIMESTAMP         | Fecha de creación del post                  |
| updated_at      | TIMESTAMP         | Fecha de última modificación del post       |

### 3. Tabla `comments`
Almacena los comentarios hechos en las publicaciones.

| Columna         | Tipo              | Restricciones                               |
|------------------|-------------------|---------------------------------------------|
| comment_id       | UUID              | PK, Identificador único del comentario      |
| post_id          | UUID              | FK, Referencias a `posts`                  |
| user_id          | UUID              | FK, Referencias a `users`                  |
| content          | TEXT              | Contenido del comentario                    |
| created_at      | TIMESTAMP         | Fecha de creación del comentario            |
| updated_at      | TIMESTAMP         | Fecha de actualización del comentario       |

### 4. Tabla `likes`
Almacena los "me gusta" que los usuarios dan a las publicaciones.

| Columna         | Tipo              | Restricciones                               |
|------------------|-------------------|---------------------------------------------|
| like_id          | UUID              | PK, Identificador único del "me gusta"     |
| post_id          | UUID              | FK, Referencias a `posts`                  |
| user_id          | UUID              | FK, Referencias a `users`                  |
| created_at      | TIMESTAMP         | Fecha en la que se dio el "me gusta"       |

### 5. Tabla `password_resets`
Maneja los tokens de restablecimiento de contraseñas.

| Columna         | Tipo              | Restricciones                               |
|------------------|-------------------|---------------------------------------------|
| reset_id         | UUID              | PK, Identificador único para el token de restablecimiento |
| user_id          | UUID              | FK, Referencias a `users`                  |
| token            | VARCHAR           | UNIQUE, Token de restablecimiento generado  |
| created_at      | TIMESTAMP         | Fecha de creación del token                 |
| expires_at      | TIMESTAMP         | Fecha de vencimiento del token              |

### 6. Tabla `follows`
Almacena las relaciones de seguimiento entre usuarios.

| Columna         | Tipo              | Restricciones                               |
|------------------|-------------------|---------------------------------------------|
| follower_id      | UUID              | FK, Referencias a `users`, Usuario que sigue a otro usuario |
| followed_id      | UUID              | FK, Referencias a `users`, Usuario que es seguido |
| created_at      | TIMESTAMP         | Fecha en la que comenzó a seguir al usuario |

![image](https://github.com/user-attachments/assets/d8afebf4-620b-48a7-b201-d19d309e094c)
