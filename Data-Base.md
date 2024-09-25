# Social Network Database Tables

## User Table
| Attribute   | Data Type | Description                                  |
|-------------|-----------|----------------------------------------------|
| userID      | int       | Primary Key, unique identifier for each user. |
| username    | string    | The username chosen by the user.             |
| password    | string    | The user's password for authentication.       |
| email       | string    | The email address of the user.                |

### Explanation
The **User** table stores the essential information for each user in the social network. It contains unique identifiers, authentication details, and basic user information.

---

## Post Table
| Attribute   | Data Type | Description                                  |
|-------------|-----------|----------------------------------------------|
| postID      | int       | Primary Key, unique identifier for each post. |
| content     | string    | The text content of the post.                |
| imageURL    | string    | URL of the image associated with the post (if any). |
| createdAt   | datetime  | The timestamp when the post was created.    |

### Explanation
The **Post** table holds the posts made by users. Each post can contain text and an optional image. The `createdAt` attribute records the time of post creation.

---

## Friendship Table
| Attribute      | Data Type | Description                                     |
|----------------|-----------|-------------------------------------------------|
| friendshipID   | int       | Primary Key, unique identifier for each friendship. |
| userID1        | int       | Foreign Key, references the first user in the friendship. |
| userID2        | int       | Foreign Key, references the second user in the friendship. |

### Explanation
The **Friendship** table tracks the relationships between users. Each record represents a friendship between two users, identified by their user IDs. 

---

## Comment Table
| Attribute   | Data Type | Description                                  |
|-------------|-----------|----------------------------------------------|
| commentID   | int       | Primary Key, unique identifier for each comment. |
| postID      | int       | Foreign Key, references the post being commented on. |
| userID      | int       | Foreign Key, references the user who made the comment. |
| content     | string    | The text content of the comment.              |
| createdAt   | datetime  | The timestamp when the comment was created.  |

### Explanation
The **Comment** table contains comments made by users on posts. Each comment is linked to a specific post and the user who made the comment. The `createdAt` attribute tracks when the comment was posted.

---

## Like Table
| Attribute   | Data Type | Description                                  |
|-------------|-----------|----------------------------------------------|
| likeID      | int       | Primary Key, unique identifier for each like. |
| postID      | int       | Foreign Key, references the post that was liked. |
| userID      | int       | Foreign Key, references the user who liked the post. |

### Explanation
The **Like** table records the likes given by users to posts. Each record associates a user with a post they liked, allowing for tracking of user engagement.

---

## Registration Table
| Attribute         | Data Type | Description                                  |
|-------------------|-----------|----------------------------------------------|
| registrationID    | int       | Primary Key, unique identifier for each registration. |
| userID            | int       | Foreign Key, references the user being registered. |
| registrationDate  | datetime  | The timestamp when the user registered.      |

### Explanation
The **Registration** table captures the registration events of users. It links to the user who registered and records the date of registration, which can be useful for analytics and user activity tracking.

---
### ER Diagram

![image](https://github.com/user-attachments/assets/0e0d4ae3-0d64-4e5c-bade-12137abc24ec)