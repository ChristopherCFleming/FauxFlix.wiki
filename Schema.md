# Postgresql Database Schema:


## 1. Users
| Column Name | Data Type | Details |
| --- | --- | -- |
| id | integer | null: false, primary key |
| email | string | null: false, unique: true |
| password_digest | string | null: false |
| session_token | string | null: false, unique: true |
| created_at | datetime | null: false |
| updated_at | datetime | null: false |
* email used to log in
* add indices on email, session_token


## 2. Videos
| Column Name | Data Type | Details |
| --- | --- | -- |
| id | integer | null: false, primary key |
| title | string | null: false |
| description | text | null: false |
| created_at | datetime | null: false |
| updated_at | datetime | null: false |
* add index on title
* active storage attachments (thumbnail and video from AWS)


# 3. Genres
| Column Name | Data Type | Details |
| --- | --- | -- |
| id | integer | null: false, primary key |
| genre | string | null: false |


# 4. Video Genres
| Column Name | Data Type | Details |
| --- | --- | -- |
| id | integer | null: false, primary key |
| video_id | integer | null: false, foreign key |
| genre_id | integer | null: false, foreign key |
* add indices on video_id, genre_id


# 5. Lists
| Column Name | Data Type | Details |
| --- | --- | -- |
| id | integer | null: false, primary key |
| video_id | integer | null: false, Foreign Key |
| user_id | integer | null: false, Foreign Key |
| created_at | datetime | null: false |
| updated_at | datetime | null: false |
* add index on video_id and user_id : unique true