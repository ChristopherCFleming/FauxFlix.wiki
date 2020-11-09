# Postgresql Database Schema:


## 1. Users
| Column Name | Data Type | Details |
| --- | --- | -- |
| ID | Integer | Not Null, Primary Key |
| Username | String | Not Null |
| Email | String | Not Null, Indexed, Unique |
| Password_Digest | String | Not Null |
| Session_Token | String | Not Null |
| Created_At | Datetime | Not Null |
| Updated_At | Datetime | Not Null |
* Email used to Log In


## 2. Videos
| Column Name | Data Type | Details |
| --- | --- | -- |
| ID | Integer | Not Null, Primary Key |
| Genre | String | Not Null |
| Title | String | Not Null |
| Description | String | Not Null |
| Short Description | String | Not Null |
| Match Percent | Decimal | Not Null |
| Created_At | Datetime | Not Null |
| Updated_At | Datetime | Not Null |
* Match Percent References Users, Ratings


## 3. Ratings
| Column Name | Data Type | Details |
| --- | --- | -- |
| Rating | Boolean |  |
| User_Id | Integer | Not Null, Indexed, Foreign Key | 
| Video_Id | Integer | Not Null, Indexed, Foreign Key |
| Created_At | Datetime | Not Null |
| Updated_At | Datetime | Not Null |
* Rating references Users, Videos
* User_Id references Users
* Video_Id references Videos


## 4. List
| Column Name | Data Type | Details |
| --- | --- | -- |
| Id | Integer | Not Null, Primary Key |
| User_Id | Integer | Not Null, Indexed, Foreign Key | 
| Video_Id | Integer | Not Null, Indexed, Foreign Key |
| Created_At | Datetime | Not Null |
| Updated_At | Datetime | Not Null |
* User_Id references Users
* Video_Id references Videos