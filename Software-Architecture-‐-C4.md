Base:

`workspace "API de Red Social" "Arquitectura del sistema API para una red social (solo backend)" {`

    `!identifiers hierarchical`

    `model {`
        `user = person "Usuario" "Un usuario que interactúa con la API mediante peticiones HTTP (GET, POST, PUT, DELETE) para gestionar perfiles, publicaciones, comentarios y me gusta."`
        `admin = person "Administrador" "Administra y modera el contenido de la red social a través de la API."`

        `apiSystem = softwareSystem "API de Red Social" "Proporciona operaciones CRUD para la red social" {`
            `restApi = container "API REST" "ASP.NET Core Web API" "Expone los endpoints que permiten realizar operaciones CRUD (usuarios, publicaciones, comentarios, me gusta)" {`
                `userController = component "UserController" "Controlador de Usuarios" "Maneja las peticiones CRUD de usuarios"`
                `postController = component "PostController" "Controlador de Publicaciones" "Maneja las peticiones CRUD de publicaciones"`
                `commentController = component "CommentController" "Controlador de Comentarios" "Maneja las peticiones CRUD de comentarios"`
                `likeController = component "LikeController" "Controlador de Me Gusta" "Maneja las peticiones CRUD de 'me gusta'"`

                `userService = component "UserService" "Servicio de Usuarios" "Contiene la lógica de negocio para la gestión de usuarios"`
                `postService = component "PostService" "Servicio de Publicaciones" "Contiene la lógica de negocio para la gestión de publicaciones"`
                `commentService = component "CommentService" "Servicio de Comentarios" "Contiene la lógica de negocio para la gestión de comentarios"`
                `likeService = component "LikeService" "Servicio de Me Gusta" "Contiene la lógica de negocio para la gestión de 'me gusta'"`
            `}`
            
            `database = container "Base de Datos" "SQL Server o JSON" "Almacena datos de usuarios, publicaciones, comentarios y me gusta" {`
                `tags "Database"`
            `}`
        `}`

        `user -> apiSystem.restApi "Envía peticiones HTTP (CRUD)"`
        `admin -> apiSystem.restApi "Administra y modera contenido"`

        `apiSystem.restApi.userController -> apiSystem.restApi.userService "Lógica de negocio"`
        `apiSystem.restApi.postController -> apiSystem.restApi.postService "Lógica de negocio"`
        `apiSystem.restApi.commentController -> apiSystem.restApi.commentService "Lógica de negocio"`
        `apiSystem.restApi.likeController -> apiSystem.restApi.likeService "Lógica de negocio"`

        `apiSystem.restApi.userService -> apiSystem.database "Lee y escribe datos"`
        `apiSystem.restApi.postService -> apiSystem.database "Lee y escribe datos"`
        `apiSystem.restApi.commentService -> apiSystem.database "Lee y escribe datos"`
        `apiSystem.restApi.likeService -> apiSystem.database "Lee y escribe datos"`
    `}`

    `views {`
        `systemContext apiSystem "DiagramaContexto" {`
            `include *`
            `autolayout lr`
        `}`

        `container apiSystem "DiagramaContenedores" {`
            `include *`
            `autolayout lr`
        `}`

        `component apiSystem.restApi "DiagramaComponentesAPI" {`
            `include *`
            `autolayout lr`
        `}`

        `styles {`
            `element "Person" {`
                `background #0080ff`
                `shape person`
            `}`
            `element "Software System" {`
                `background #1eba79`
            `}`
            `element "Container" {`
                `background #23d98d`
            `}`
            `element "Component" {`
                `background #85C1E9`
            `}`
            `element "Database" {`
                `shape cylinder`
            `}`
        `}`
    `}`

    `configuration {`
        `scope softwaresystem`
    `}`
`}`

[C4](https://structurizr.com/dsl)