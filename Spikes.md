# DATA REDUNDANCY IN POSTGRES

Data redundancy in PostgreSQL, or any database system, refers to the duplication of data or information in different parts of the database. This can be done intentionally to improve availability, performance, or security, but it can also lead to issues like inconsistencies if not properly managed.

## Common forms of implementing data redundancy:

### 1. Data Replication

- **Master-Slave Replication**: A primary copy of the database (master) is maintained, along with one or more read-only copies (slaves). The slaves are constantly updated as data changes in the master. Replication can be:
  - **Synchronous**: Real-time updates.
  - **Asynchronous**: With some delay in synchronization.

- **Logical Replication**: PostgreSQL allows replicating only certain tables or parts of a database, which is useful if only part of the data needs to be duplicated on another server.

![image](https://github.com/user-attachments/assets/a8869fdb-edf3-4948-aa65-8b3bbe7e29c9)

### 2. Sharding and Partitioning

Dividing data into multiple databases or tables, where some columns or records may be duplicated across different shards or partitions to balance the load or improve data access.

![image](https://github.com/user-attachments/assets/dd8c9a92-b814-42eb-b8b3-abcc991d230c)

### 3. Materialized Views

Materialized views store a copy of the results of a query on disk. While this is not a duplication of the original tables, it is a way to store redundant data to improve the speed of specific queries.

![image](https://github.com/user-attachments/assets/b4eb08c8-0134-4ba7-9f69-1366242bceb2)

### 4. Denormalization

Instead of using a highly normalized database design, certain data may be duplicated in different tables to avoid costly joins and speed up queries. This requires additional mechanisms to maintain data consistency.

## Benefits of redundancy:

- **Availability**: If a node or server fails, the data will still be available on other nodes.
- **Performance**: Accessing data from local replicas or materialized views can be faster than running complex queries on the main database.
- **Scalability**: It allows distributing the read load across multiple nodes (read-only replicas).

## Disadvantages and challenges:

- **Inconsistency**: If redundant data is not synchronized properly, discrepancies can occur.
- **Storage Overhead**: Redundancy consumes more disk space.
- **Complexity**: The system to synchronize data between different parts of the database can be complex to implement and maintain.
