Base:
![image](https://github.com/user-attachments/assets/85378e6c-e9a4-4314-adfd-48ee5d5658f7)


![image](https://github.com/user-attachments/assets/93022991-b27e-447c-ace9-5e858c7cf8c9)

![image](https://github.com/user-attachments/assets/dfb1bac9-ac9b-4cef-b4f5-f45039830fc1)
![image](https://github.com/user-attachments/assets/b9b5df35-879b-4328-9165-42cbfc370189)


[C4](https://structurizr.com/dsl)

---

## 1. **Context Diagram (Diagrama de Contexto)**

### Descripción:
El **diagrama de contexto** proporciona una visión general de alto nivel sobre cómo el sistema se integra en su entorno. Muestra quiénes interactúan con la API y cómo lo hacen.

### Elementos:
- **Usuario (user)**: Representa a los usuarios finales que interactúan con la API a través de una aplicación web (frontend). Estos usuarios gestionan su perfil, publican contenido, interactúan con publicaciones, comentarios y me gusta.
- **Web Application**: Es el frontend que utilizan tanto los usuarios como los administradores para interactuar con la API.
- **Social Network API**: El backend que provee las operaciones CRUD para los recursos principales de la red social (usuarios, publicaciones, comentarios, me gusta).

### Justificación:
El diagrama de contexto ayuda a visualizar de forma clara las interacciones entre los actores externos y el sistema, proporcionando una visión general de qué usuarios interactúan con qué partes de la aplicación, facilitando la comunicación con stakeholders no técnicos.

---

## 2. **Container Diagram (Diagrama de Contenedores)**

### Descripción:
El **diagrama de contenedores** detalla los diferentes contenedores dentro del sistema y cómo se relacionan entre ellos. En este caso, muestra cómo el **Social Network API** está compuesto por varios componentes como una API REST y bases de datos.

### Elementos:
- **REST API**: Implementada en **ASP.NET Core**, maneja las operaciones CRUD para recursos clave: usuarios, publicaciones, comentarios y me gusta.
- **Primary Database (PostgreSQL)**: La base de datos principal que almacena todos los datos de la aplicación (usuarios, publicaciones, etc.).
- **Load Balancer**: Se encarga de distribuir las operaciones de lectura entre las diferentes réplicas de bases de datos para balancear la carga de trabajo y optimizar el rendimiento.
- **Replica Databases**: Réplicas de la base de datos principal optimizadas para leer información específica de los diferentes componentes (usuarios, publicaciones, comentarios y me gusta).

### Justificación:
Este diagrama permite entender cómo se estructuran las distintas partes del backend. Ayuda a la toma de decisiones técnicas, como qué tecnologías usar, cómo distribuir la carga y asegurar que el sistema escale correctamente, con una arquitectura diseñada para tolerar grandes volúmenes de datos y peticiones.

---

## 3. **Component Diagram (Diagrama de Componentes)**

### Descripción:
El **diagrama de componentes** se centra en la estructura interna del **REST API**. Muestra los diferentes componentes de la API y sus interacciones.

### Elementos:
- **UserController, PostController, CommentController, LikeController**: Cada controlador maneja las peticiones CRUD para su respectivo recurso.
- **UserService, PostService, CommentService, LikeService**: Servicios que encapsulan la lógica de negocio para cada recurso. Los controladores delegan la lógica de negocio a estos servicios.
- **Primary Database**: La base de datos donde se almacenan los datos escritos por los servicios.

### Justificación:
Este nivel de detalle es útil para los desarrolladores, ya que clarifica las responsabilidades de cada parte del sistema. Facilita la implementación, el mantenimiento y las pruebas, asegurando que cada componente sea independiente y responsable de una parte específica de la lógica de la aplicación.

---

## 4. **Capa de Persistencia y Réplicas de Bases de Datos**

### Descripción:
- **Primary Database**: Aquí se almacenan los datos definitivos para usuarios, publicaciones, comentarios y me gusta.
- **Load Balancer**: El balanceador de carga se asegura de que las operaciones de lectura se distribuyan entre las réplicas para mejorar la eficiencia y evitar sobrecarga en la base de datos principal.
- **Replica Databases**: Optimiza la lectura de diferentes tipos de datos (usuarios, publicaciones, etc.), lo que reduce la carga en la base de datos primaria y mejora la respuesta a solicitudes de lectura intensivas.

### Justificación:
La capa de persistencia con réplicas de bases de datos mejora el rendimiento del sistema al distribuir las lecturas, lo que es crítico en aplicaciones con un gran volumen de usuarios y operaciones simultáneas. Además, tener una base de datos primaria para las escrituras asegura la consistencia de los datos.

---

## 5. **Beneficios Globales de la Arquitectura**

1. **Escalabilidad**: Con el uso de un balanceador de carga y réplicas de bases de datos para operaciones de lectura, el sistema puede escalar horizontalmente, permitiendo manejar un alto volumen de usuarios y peticiones.
   
2. **Mantenimiento y Separación de Preocupaciones**: La separación entre controladores y servicios facilita el mantenimiento y la extensibilidad de la API. Cada componente tiene una responsabilidad bien definida, lo que hace más sencillo modificar o añadir funcionalidades.

3. **Resiliencia**: Las réplicas de bases de datos y el balanceador de carga ayudan a reducir la carga en la base de datos principal, minimizando el riesgo de fallos por sobrecarga. Esto también mejora la disponibilidad del sistema.

4. **Claridad en las Interacciones**: Los diagramas en cada nivel (contexto, contenedores, componentes) ofrecen diferentes grados de detalle que ayudan a comprender el sistema desde la perspectiva de los stakeholders técnicos y no técnicos.

---

### Conclusión

Esta documentación de C4 ayuda a visualizar la arquitectura de la API de la red social a distintos niveles de abstracción, lo cual facilita la comunicación entre el equipo técnico y los stakeholders. La estructura modular de la API, con un enfoque en escalabilidad y resiliencia, garantiza que el sistema sea fácil de mantener y capaz de manejar el crecimiento a largo plazo.