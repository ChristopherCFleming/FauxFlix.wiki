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
| genre_id | integer | null: false, foreign key |
| created_at | datetime | null: false |
| updated_At | datetime | null: false |
* add indices on title, genre_id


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
| created_at | datetime | null: false |
| updated_at | datetime | null: false |
* add index on video_id

# 6.Users' Video Lists
| Column Name | Data Type | Details |
| --- | --- | -- |
| id | integer | null: false, primary key |
| user_id | integer | null: false, foreign key|
| list_id | integer | null: false, foreign key |
* add indices on user_id, list_id