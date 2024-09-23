Base:
![image](https://github.com/user-attachments/assets/85378e6c-e9a4-4314-adfd-48ee5d5658f7)


workspace "Social Network API" "System architecture for a social network API (backend only)" {

    !identifiers hierarchical

    model {
        user = person "Usuario" "Un usuario que interactúa con la API mediante peticiones HTTP (GET, POST, PUT, DELETE) para gestionar perfiles, publicaciones, comentarios y me gusta."
        admin = person "Administrador" "Administra y modera el contenido de la red social a través de la API."

        webApp = softwareSystem "Web Application" "The frontend application through which users and admins interact with the API."
        apiSystem = softwareSystem "Social Network API" "Provides CRUD operations for the social network" {
            restApi = container "REST API" "ASP.NET Core Web API" "Exposes endpoints to perform CRUD operations (users, posts, comments, likes)" {
                userController = component "UserController" "User Controller" "Handles CRUD requests for users"
                postController = component "PostController" "Post Controller" "Handles CRUD requests for posts"
                commentController = component "CommentController" "Comment Controller" "Handles CRUD requests for comments"
                likeController = component "LikeController" "Like Controller" "Handles CRUD requests for likes"

                userService = component "UserService" "User Service" "Contains business logic for managing users"
                postService = component "PostService" "Post Service" "Contains business logic for managing posts"
                commentService = component "CommentService" "Comment Service" "Contains business logic for managing comments"
                likeService = component "LikeService" "Like Service" "Contains business logic for managing likes"
            }

            databasePrimary = container "Primary Database" "PostgreSQL" "Stores data for users, posts, comments, and likes" {
                tags "Database"
                description "Primary database with data redundancy."
            }

            databaseReplica1 = container "Replica Database 1" "PostgreSQL" "Replica of the primary database for redundancy and load balancing." {
                tags "Database"
                description "Handles read operations to reduce load on the primary database."
            }
            databaseReplica2 = container "Replica Database 2" "PostgreSQL" "Replica of the primary database for redundancy and load balancing." {
                tags "Database"
                description "Handles read operations to reduce load on the primary database."
            }
            databaseReplica3 = container "Replica Database 3" "PostgreSQL" "Replica of the primary database for redundancy and load balancing." {
                tags "Database"
                description "Handles read operations to reduce load on the primary database."
            }
            databaseReplica4 = container "Replica Database 4" "PostgreSQL" "Replica of the primary database for redundancy and load balancing." {
                tags "Database"
                description "Handles read operations to reduce load on the primary database."
            }
        }

        user -> webApp "Envía peticiones HTTP (CRUD)"
        admin -> apiSystem.restApi "Administra y modera contenido"
        webApp -> apiSystem.restApi "Sends HTTP requests (CRUD)"
        
        apiSystem.restApi.userController -> apiSystem.restApi.userService "Business logic"
        apiSystem.restApi.postController -> apiSystem.restApi.postService "Business logic"
        apiSystem.restApi.commentController -> apiSystem.restApi.commentService "Business logic"
        apiSystem.restApi.likeController -> apiSystem.restApi.likeService "Business logic"

        apiSystem.restApi.userService -> apiSystem.databasePrimary "Reads and writes data"
        apiSystem.restApi.postService -> apiSystem.databasePrimary "Reads and writes data"
        apiSystem.restApi.commentService -> apiSystem.databasePrimary "Reads and writes data"
        apiSystem.restApi.likeService -> apiSystem.databasePrimary "Reads and writes data"

        apiSystem.databasePrimary -> apiSystem.databaseReplica1 "Replicates data for redundancy"
        apiSystem.databasePrimary -> apiSystem.databaseReplica2 "Replicates data for redundancy"
        apiSystem.databasePrimary -> apiSystem.databaseReplica3 "Replicates data for redundancy"
        apiSystem.databasePrimary -> apiSystem.databaseReplica4 "Replicates data for redundancy"
    }

    views {
        systemContext apiSystem "context_diagram" {
            include *
            autolayout lr
        }

        container apiSystem "container_diagram" {
            include *
            autolayout lr
        }

        component apiSystem.restApi "api_components_diagram" {
            include *
            autolayout lr
        }

        styles {
            element "Person" {
                background #0080ff
                shape person
            }
            element "Software System" {
                background #1eba79
            }
            element "Container" {
                background #23d98d
            }
            element "Component" {
                background #85C1E9
            }
            element "Database" {
                shape cylinder
            }
        }
    }

    configuration {
        scope softwareSystem
    }
}



[C4](https://structurizr.com/dsl)