
## DB Schema

The database is SQLite. Columns are `NOT NULL` unless marked nullable. SQLite stores `boolean` values as `0` or `1`.

```mermaid
erDiagram
    users ||--o{ topics : creates
    users ||--o{ posts : writes
    users ||--o{ comments : writes
    users ||--o{ post_votes : casts
    users ||--o{ comment_votes : casts
    topics ||--o{ posts : contains
    posts ||--o{ comments : has
    posts ||--o{ post_votes : receives
    comments |o--o{ comments : "is replied to by"
    comments ||--o{ comment_votes : receives

    users {
        integer id PK
        text username UK
        text password_hash
        text display_name "nullable"
        text avatar_url "nullable"
    }
    topics {
        integer id PK
        integer user_id FK
        text name
        boolean archived
        timestamp created_on
        timestamp updated_on
    }
    posts {
        integer id PK
        integer user_id FK
        integer topic_id FK
        text title
        text content
        boolean deleted
        timestamp created_on
        timestamp updated_on
    }
    comments {
        integer id PK
        integer user_id FK
        integer post_id FK
        integer parent_id FK "nullable"
        text message
        boolean deleted
        timestamp created_on
        timestamp updated_on
    }
    post_votes {
        integer post_id PK, FK
        integer user_id PK, FK
        integer value "0, 1 or -1"
        timestamp updated_on
    }
    comment_votes {
        integer comment_id PK, FK
        integer user_id PK, FK
        integer value "0, 1 or -1"
        timestamp updated_on
    }
```

### Design decisions

- **One vote per user.** The primary key of `post_votes` is `(post_id, user_id)`, so the database rejects a second vote by the same user on the same post. `comment_votes` does the same with `(comment_id, user_id)`.
- **Two vote tables.** A foreign key can point to only one table. Separate tables let the database check that the post or comment being voted on exists.
- **Vote values.** `value` is `1` for an upvote, `-1` for a downvote and `0` for a removed vote, enforced by `CHECK (value IN (0, 1, -1))`.
- **Unlimited replies.** `comments.parent_id` points to the comment being replied to. It is null for a top-level comment. Every comment also stores its `post_id`, so one query loads all the comments on a post.
- **Deletion never removes another user's writing.** The rule depends on what is being deleted: <br />
  Topic -> Has no posts -> The row is deleted. <br />
  Topic -> Has posts -> It cannot be deleted, only archived. <br />
  Post -> Has no comments -> The row and its votes are deleted. <br />
  Post -> Has comments -> The row stays, its title and content are cleared, and `deleted` is set to true. <br />
  Comment -> Always -> The row stays, its message is cleared, and `deleted` is set to true.

- **The database backs up the deletion rules.** The foreign keys `posts.topic_id` and `comments.post_id` use `ON DELETE RESTRICT`, so SQLite refuses to delete a topic that has posts or a post that has comments. `post_votes.post_id` uses `ON DELETE CASCADE`, so a post's votes are deleted with it. SQLite ignores foreign keys by default, so the backend turns them on for every connection with `PRAGMA foreign_keys = ON`.
- **Archived topics.** When `archived` is true, the backend rejects every change to the topic and to its posts, comments, and votes. Only the owner can unarchive it.
