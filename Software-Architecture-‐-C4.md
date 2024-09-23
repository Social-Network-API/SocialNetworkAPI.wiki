Base:
![image](https://github.com/user-attachments/assets/85378e6c-e9a4-4314-adfd-48ee5d5658f7)

---

## 1. **Context Diagram (Diagrama de Contexto)**

### Descripción:
El **diagrama de contexto** proporciona una visión general de alto nivel sobre cómo el sistema se integra en su entorno. Muestra quiénes interactúan con la API y cómo lo hacen.

### Elementos:
- **Usuario (user)**: Representa a los usuarios finales que interactúan con la API a través de una aplicación web (frontend). Estos usuarios gestionan su perfil, publican contenido, interactúan con publicaciones, comentarios y me gusta.
- **Web Application**: Es el frontend que utilizan tanto los usuarios como los administradores para interactuar con la API.
- **Social Network API**: El backend que provee las operaciones CRUD para los recursos principales de la red social (usuarios, publicaciones, comentarios, me gusta).

### Ilustración:
![image](https://github.com/user-attachments/assets/93022991-b27e-447c-ace9-5e858c7cf8c9)


---

## 2. **Container Diagram (Diagrama de Contenedores)**

### Descripción:
El **diagrama de contenedores** detalla los diferentes contenedores dentro del sistema y cómo se relacionan entre ellos. En este caso, muestra cómo el **Social Network API** está compuesto por varios componentes como una API REST y bases de datos.

### Elementos:
- **REST API**: Implementada en **ASP.NET Core**, maneja las operaciones CRUD para recursos clave: usuarios, publicaciones, comentarios y me gusta.
- **Primary Database (PostgreSQL)**: La base de datos principal que almacena todos los datos de la aplicación (usuarios, publicaciones, etc.).
- **Load Balancer**: Se encarga de distribuir las operaciones de lectura entre las diferentes réplicas de bases de datos para balancear la carga de trabajo y optimizar el rendimiento.
- **Replica Databases**: Réplicas de la base de datos principal optimizadas para leer información específica de los diferentes componentes (usuarios, publicaciones, comentarios y me gusta).

### Ilustración:
![image](https://github.com/user-attachments/assets/dfb1bac9-ac9b-4cef-b4f5-f45039830fc1)

---

## 3. **Component Diagram (Diagrama de Componentes)**

### Descripción:
El **diagrama de componentes** se centra en la estructura interna del **REST API**. Muestra los diferentes componentes de la API y sus interacciones.

### Elementos:
- **UserController, PostController, CommentController, LikeController**: Cada controlador maneja las peticiones CRUD para su respectivo recurso.
- **UserService, PostService, CommentService, LikeService**: Servicios que encapsulan la lógica de negocio para cada recurso. Los controladores delegan la lógica de negocio a estos servicios.
- **Primary Database**: La base de datos donde se almacenan los datos escritos por los servicios.

### Ilustración:
![image](https://github.com/user-attachments/assets/b9b5df35-879b-4328-9165-42cbfc370189)

---

## 4. **Capa de Persistencia y Réplicas de Bases de Datos**
La capa de persistencia con réplicas de bases de datos mejora el rendimiento del sistema al distribuir las lecturas, lo que es crítico en aplicaciones con un gran volumen de usuarios y operaciones simultáneas.

### Descripción:
- **Primary Database**: Aquí se almacenan los datos definitivos para usuarios, publicaciones, comentarios y me gusta.
- **Load Balancer**: El balanceador de carga se asegura de que las operaciones de lectura se distribuyan entre las réplicas para mejorar la eficiencia y evitar sobrecarga en la base de datos principal.
- **Replica Databases**: Optimiza la lectura de diferentes tipos de datos (usuarios, publicaciones, etc.), lo que reduce la carga en la base de datos primaria y mejora la respuesta a solicitudes de lectura intensivas.


### Ilustración:
![image](https://github.com/user-attachments/assets/46ca6069-4263-497c-951d-ca79919aec7a)

---

## 5. **Beneficios Globales de la Arquitectura**

1. **Escalabilidad**: Con el uso de un balanceador de carga y réplicas de bases de datos para operaciones de lectura, el sistema puede escalar horizontalmente, permitiendo manejar un alto volumen de usuarios y peticiones.
   
2. **Mantenimiento y Separación de Preocupaciones**: La separación entre controladores y servicios facilita el mantenimiento y la extensibilidad de la API. 

---
### Links
[C4](https://structurizr.com/dsl)
