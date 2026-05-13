---
title: "Designing a Scalable Database Schema for Reddit-like Comments"
source: "https://www.lldcoding.com/designing-a-scalable-database-schema-for-reddit-like-comments-part-1#heading-1-understanding-reddits-comment-structure"
author:
  - "[[Subhahu Jain]]"
published: 2024-11-01
created: 2026-05-13
description: "INTRODUCTIONDesigning a database for a Reddit-like comment system presents unique challenges due to the hierarchical and potentially infinite nesting of comments. Efficiently storing, retrieving, and managing these comments requires a robust databas..."
tags:
  - "clippings"
---
## Table of contents

***INTRODUCTION***

Designing a database for a Reddit-like comment system presents unique challenges due to the hierarchical and potentially infinite nesting of comments. Efficiently storing, retrieving, and managing these comments requires a robust database schema that can handle complex queries and high traffic. In this comprehensive guide, we'll explore various methods to model hierarchical data in relational databases, delve into the pros and cons of each, and ultimately design an optimized schema suitable for a Reddit-style platform.Start writing today. Use the button below to create a Substack of your own

## 1\. Understanding Reddit’s Comment Structure

Reddit’s comment system allows users to engage in discussions through nested comments, forming a tree-like structure. Key characteristics include:

- **Infinite Nesting**: Comments can be nested to any depth.
- **High Read and Write Volume**: Popular posts may have thousands of comments.
- **Dynamic Sorting**: Comments can be sorted by new, top, controversial, etc.
- **User Interaction**: Upvotes, downvotes, and user metadata are associated with comments.

## 2\. Key Design Considerations

When designing the database schema, consider the following:

- **Read Efficiency**: Ability to fetch a comment and its entire subtree efficiently.
- **Write Performance**: Quick insertion of new comments without significant overhead.
- **Scalability**: Handle growing data volume and user load.
- **Flexibility**: Support various query patterns and sorting mechanisms.

---

## 3\. Modeling Hierarchical Data

Several models exist to represent hierarchical data in relational databases. We’ll explore each method, discussing their advantages and disadvantages.

### a. Adjacency List Model

Each record contains a reference to its parent, forming a simple parent-child relationship.

**Schema:**

```sql
CREATE TABLE Comment (
    id INT PRIMARY KEY AUTO_INCREMENT,
    post_id INT NOT NULL,
    parent_id INT NULL,
    content TEXT NOT NULL,
    author_id INT NOT NULL,
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (parent_id) REFERENCES Comment(id)
);
```

![](https://substackcdn.com/image/fetch/w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fe92de137-786d-46a9-8867-6633975ac6a5_1762x1212.png)

**Advantages:**

- Simple and easy to implement.
- Efficient for direct parent or child queries.

**Disadvantages:**

- Inefficient for retrieving entire subtrees.
- Requires recursive queries or multiple joins.

### b. Nested Sets Model

Uses left and right values to represent the hierarchy, allowing entire subtrees to be fetched efficiently.

**Schema:**

```sql
CREATE TABLE Comment (
    id INT PRIMARY KEY AUTO_INCREMENT,
    post_id INT NOT NULL,
    lft INT NOT NULL,
    rgt INT NOT NULL,
    content TEXT NOT NULL,
    author_id INT NOT NULL,
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

![](https://substackcdn.com/image/fetch/w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F4edac246-ce55-4032-8b66-cfe854f80960_1634x1550.png)

***Example***

![](https://substackcdn.com/image/fetch/w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F53fa909b-aab0-4047-a93b-7ddbfc009e0b_1240x300.png)

![](https://substackcdn.com/image/fetch/w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fa4619e07-e2a4-41f6-b793-12c4221860c9_1282x382.png)

**Advantages:**

- Efficient subtree retrieval with a single query.

**Disadvantages:**

- Complicated inserts and updates.
- Requires recalculating left and right values for many nodes.

**Explanation Video**

![](https://www.youtube.com/watch?v=RA7TBNypNTI)

### c. Materialized Paths

Stores the path to each node as a string, simplifying certain queries.

**Schema:**

```sql
CREATE TABLE Comment (
    id INT PRIMARY KEY AUTO_INCREMENT,
    post_id INT NOT NULL,
    path VARCHAR(255) NOT NULL,
    content TEXT NOT NULL,
    author_id INT NOT NULL,
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

![](https://substackcdn.com/image/fetch/w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F822606ee-d9cc-4c51-9937-dca9e47aab4c_1634x1550.png)

***Example***

![](https://substackcdn.com/image/fetch/w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F5de5b114-1b15-4431-8acb-2e3ad76330ca_1420x414.png)

![](https://substackcdn.com/image/fetch/w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F2b1f795a-566f-4b70-8669-704fedf8c7cc_1402x400.png)

**Advantages:**

- Simplifies ancestor or descendant queries using string matching.

**Disadvantages:**

- Path updates are required when moving nodes.
- Limited by maximum path string length.

**Explanation Video**

![](https://www.youtube.com/watch?v=l5TNm7cllZs)

### d. Closure Table

Stores all ancestor-descendant relationships, allowing efficient traversal of the hierarchy.

**Schema:**

```sql
CREATE TABLE Comment (
    id INT PRIMARY KEY AUTO_INCREMENT,
    post_id INT NOT NULL,
    parent_id INT NULL,
    content TEXT NOT NULL,
    author_id INT NOT NULL,
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (parent_id) REFERENCES Comment(id)
);

CREATE TABLE CommentClosure (
    ancestor_id INT NOT NULL,
    descendant_id INT NOT NULL,
    depth INT NOT NULL,
    PRIMARY KEY (ancestor_id, descendant_id),
    FOREIGN KEY (ancestor_id) REFERENCES Comment(id),
    FOREIGN KEY (descendant_id) REFERENCES Comment(id)
);
```

![](https://substackcdn.com/image/fetch/w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F0492ad24-21b4-4538-9bfb-49614735d1b1_1240x1550.png)

**Advantages:**

- Efficient for querying ancestors and descendants.
- Supports complex hierarchical queries.

**Disadvantages:**

- Increased storage due to additional table.
- Inserts and deletes are more complex.

**Explanation Video**

![](https://www.youtube.com/watch?v=wj-JiabcvjQ)

---

## 4\. Choosing the Optimal Approach

Given the requirements of a Reddit-like comment system—particularly the need for efficient reads of entire comment threads—the **Closure Table** model emerges as the most suitable choice. It provides a good balance between read efficiency and manageable write complexity.

---

## 5\. Designing the Database Schema

Here’s the finalized schema incorporating the Closure Table approach.

**Comment Table:**

```sql
CREATE TABLE Comment (
    id INT PRIMARY KEY AUTO_INCREMENT,
    post_id INT NOT NULL,
    parent_id INT NULL,
    content TEXT NOT NULL,
    author_id INT NOT NULL,
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (post_id) REFERENCES Post(id),
    FOREIGN KEY (parent_id) REFERENCES Comment(id),
    FOREIGN KEY (author_id) REFERENCES User(id)
);
```

**CommentClosure Table:**

```sql
CREATE TABLE CommentClosure (
    ancestor_id INT NOT NULL,
    descendant_id INT NOT NULL,
    depth INT NOT NULL,
    PRIMARY KEY (ancestor_id, descendant_id),
    FOREIGN KEY (ancestor_id) REFERENCES Comment(id) ON DELETE CASCADE,
    FOREIGN KEY (descendant_id) REFERENCES Comment(id) ON DELETE CASCADE
);
```

**Additional Tables:**

```sql
CREATE TABLE Post (
    id INT PRIMARY KEY AUTO_INCREMENT,
    title VARCHAR(255) NOT NULL,
    content TEXT NOT NULL,
    author_id INT NOT NULL,
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (author_id) REFERENCES User(id)
);

CREATE TABLE User (
    id INT PRIMARY KEY AUTO_INCREMENT,
    username VARCHAR(50) NOT NULL UNIQUE,
    email VARCHAR(100) NOT NULL UNIQUE,
    password_hash VARCHAR(255) NOT NULL,
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

![](https://substackcdn.com/image/fetch/w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F45ad5736-f726-4cd2-bc84-db4e7bfd1237_1172x1654.png)

---

## 6\. Implementing Comment Operations

### Inserting Comments

When a new comment is added, we need to update both the `Comment` and `CommentClosure` tables.

**Steps:**

1. **Insert into** `Comment` **table.**
2. **Insert into** `CommentClosure` **table:**
	- Insert a row where the comment is both ancestor and descendant (depth = 0).
		- Insert rows for all ancestors of the parent comment.

**SQL Example:**

```sql
-- Step 1: Insert the comment
INSERT INTO Comment (post_id, parent_id, content, author_id)
VALUES (?, ?, ?, ?);

-- Assume the new comment's ID is LAST_INSERT_ID()

-- Step 2: Insert into CommentClosure
-- Insert self-reference
INSERT INTO CommentClosure (ancestor_id, descendant_id, depth)
VALUES (LAST_INSERT_ID(), LAST_INSERT_ID(), 0);

-- Insert ancestor paths
INSERT INTO CommentClosure (ancestor_id, descendant_id, depth)
    SELECT ancestor_id, LAST_INSERT_ID(), depth + 1
    FROM CommentClosure
    WHERE descendant_id = ?; -- parent_id
```

![](https://substackcdn.com/image/fetch/w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fda24784a-38f0-4c38-acc2-cd913a0e137d_1172x766.png)

### Retrieving Comment Trees

To display a comment thread, we need to fetch a comment and all its descendants.

**SQL Query:**

```sql
SELECT c.*, cc.depth
FROM CommentClosure cc
JOIN Comment c ON cc.descendant_id = c.id
WHERE cc.ancestor_id = ?
ORDER BY cc.depth ASC, c.created_at ASC;
```

![](https://substackcdn.com/image/fetch/w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fc6abd386-9d53-410c-bd01-97211f4d38a4_800x344.png)

**Parameters:**

- Replace `?` with the ID of the root comment or post.

---

## 7\. Performance Considerations

- **Indexing**: Ensure indexes are created on foreign keys and commonly queried columns.
- **Caching**: Implement caching strategies for frequently accessed comment threads.
- **Pagination**: Load comments in chunks to improve response times.
- **Denormalization**: In some cases, denormalizing data can improve read performance at the expense of write complexity.