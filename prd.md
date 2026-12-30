# CVWO

## Table of Contents

1. [User stories](#user-stories)
   - [Core features](#core-features)
   - [Additional features](#additional-features)
2. [DB Schema](#db-schema)
   - [Design decisions](#design-decisions)
3. [Dependencies](#dependencies)
4. [Future Plans](#future-plans-if-time-permits)

This is a forum for anyone who wants to rant, share stories, and interact with other people.

## User stories

A **visitor** is anyone who opens the forum.
A **user** is someone who has logged in.
A user can also do everything a visitor can.

### Core features

#### Accounts

- As a visitor, I can sign up and log in with a username and password, so that my topics, posts, and comments belong to me.
- As a user, I can log out, so that nobody else can use my account on a shared device.

#### Topics

- As a visitor, I can see all the topics the second I open the page, including who created each one, so that I can find something to read.
- As a visitor, I can open a topic to see the list of all its posts.
- As a user, I can create new topics, so that I can start a space for something I care about.
- As a user, I can edit only the topics that I created.
- As a user, I can delete a topic that I created only while it has no posts.
- As a user, I can archive a topic that I created once it has posts, so that the discussion ends without anyone losing their work. The topic and all its posts and comments become read-only, including their votes.
- As a user, I can unarchive a topic that I archived, so that the discussion can start again.

#### Posts

- As a visitor, I can focus on one post to read its full content and see the comments below it.
- As a user, I can create a post in a topic, so that I can start a discussion.
- As a user, I can edit or delete only my own posts, so that I stay in control of what I wrote. A post with no comments is removed completely. A post with comments loses its content and is shown as deleted, so that the comments are kept.

#### Comments

- As a visitor, I can read the comments on a post.
- As a user, I can comment on a post, so that I can join the discussion.
- As a user, I can edit or delete only my own comments. A deleted comment loses its content and is shown as deleted, so that the replies below it still make sense.

### Additional features

- As a visitor, I can see replies nested under the comment they answer, so that I can follow each conversation.
- As a user, I can reply to any comment or reply, with no limit on the number of levels.
- As a visitor, I can see at a glance how many upvotes and downvotes each post and comment has, so that I know what others found useful.
- As a user, I can upvote or downvote a post or comment. I get only one vote on each, so that the counts stay fair, and I can remove my vote if I change my mind.
- As a visitor, I can see at a glance the most trending post in each topic, or the latest post if nothing is trending, so that I don't waste my time opening quiet topics. Trending means the post that got the most upvotes in the last 24 hours.
- As a user, I can write my posts in Markdown, so that they are formatted automatically.
- As a user, I can edit my profile picture and display name, so that others can recognise me.
- As a visitor, I can see how many comments a post has, so that I can tell how much attention it got.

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
        integer value "1 or -1"
        timestamp created_on
    }
    comment_votes {
        integer comment_id PK, FK
        integer user_id PK, FK
        integer value "1 or -1"
        timestamp created_on
    }
```

### Design decisions

- **One vote per user.** The primary key of `post_votes` is `(post_id, user_id)`, so the database rejects a second vote by the same user on the same post. `comment_votes` does the same with `(comment_id, user_id)`.
- **Two vote tables.** A foreign key can point to only one table. Separate tables let the database check that the post or comment being voted on exists.
- **Vote values.** `value` is `1` for an upvote and `-1` for a downvote, enforced by `CHECK (value IN (1, -1))`.
- **Unlimited replies.** `comments.parent_id` points to the comment being replied to. It is null for a top-level comment. Every comment also stores its `post_id`, so one query loads all the comments on a post.
- **Deletion never removes another user's writing.** The rule depends on what is being deleted:

  | Item | Condition | What happens |
  | --- | --- | --- |
  | Topic | Has no posts | The row is deleted. |
  | Topic | Has posts | It cannot be deleted, only archived. |
  | Post | Has no comments | The row and its votes are deleted. |
  | Post | Has comments | The row stays, its title and content are cleared, and `deleted` is set to true. |
  | Comment | Always | The row stays, its message is cleared, and `deleted` is set to true. |

- **The database backs up the deletion rules.** The foreign keys `posts.topic_id` and `comments.post_id` use `ON DELETE RESTRICT`, so SQLite refuses to delete a topic that has posts or a post that has comments. `post_votes.post_id` uses `ON DELETE CASCADE`, so a post's votes are deleted with it. SQLite ignores foreign keys by default, so the backend turns them on for every connection with `PRAGMA foreign_keys = ON`.
- **Archived topics.** When `archived` is true, the backend rejects every change to the topic and to its posts, comments, and votes. Only the owner can unarchive it.

## Dependencies

- Frontend (React.js with TypeScript)
  - [Vite](https://vite.dev/) : to run and build the frontend.
  - [MUI](https://mui.com/) : for the UI of the entire app.
  - [React Router](https://reactrouter.com/) : to handle the pages and routing.
  - [react-markdown](https://github.com/remarkjs/react-markdown) : to show the posts written in Markdown. Good thing is this automaticaly cleans up and doesnt let anything malicious run
  - [react-md-editor](https://github.com/uiwjs/react-md-editor) : the editor for writing posts. Gives a live preview with menu options for bold, italics, etc so non markdown users can also work on it. The preview can render raw HTML though, so I'll add [rehype-sanitize](https://github.com/rehypejs/rehype-sanitize) to clean it.
- Backend (Go)
  - [SQLite](https://www.sqlite.org/) : to store all the data. Small, simple, in-house, clean and perfect for this project.
  - [modernc.org/sqlite](https://pkg.go.dev/modernc.org/sqlite) : the driver that lets Go talk to SQLite.
  - [bcrypt](https://pkg.go.dev/golang.org/x/crypto/bcrypt) : to hash passwords. 
  - [golang-jwt](https://github.com/golang-jwt/jwt) : for the login tokens. 
  - HTTP framework: not decided yet. But leaning towards chi due to docgen
  - Writing the queries: not decided yet, either sqlx, sqlc or raw `database/sql`.
- Hosting
  - Backend: Docker on an AWS EC2 instance, with the SQLite file on a Docker volume. *Why: the data survives even when I replace the container.*
  - Frontend: Vercel. I get a nice free domain.

## Future Plans (If time permits)

- try implementing Image, Video & Audio Uploads
- try email verification
