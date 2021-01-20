## users

| column name     | data type | details                   |   
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |  
| user_name       | string    | not null, indexed, unique |     
| password_digest | string    | not null                  |  
| session_token   | string    | not null, indexed, unique |   
| created_at      | datetime  | not null                  |   
| updated_at      | datetime  | not null                  |   

* User has_many `routes`
* User has_many workouts through `routes`
* User has_many `comments`


## routes

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| title       | string    | not null              |
| start_point | float     | not null              |
| end_point   | float     | not null              |
| user_id     | integer   | not null              |
| created_at  | datetime  | not null              |  
| updated_at  | datetime  | not null              |   

* route belongs to `User`
* route has_many `workouts`
* image of route included

## workouts

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| title       | string    | not null              |
| description | string    | not null              |
| time        | float     | not null              |
| date         | date     | not null              |
| route_id    | integer   | not null              |
| type        |string     | not null              |
| created_at  | datetime  | not null              |  
| updated_at  | datetime  | not null              |    

* Workout's `route_id` belongs_to `route`
* Workout has_many `comments`

## Bonus

## friends

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null              |
| friend_id   | integer   | not null              |
| created_at  | datetime  | not null              |   
| updated_at  | datetime  | not null              |   


## comments

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null              |
| comment     | string    | not null              |
| workout_id  | integer   | not null              |
| created_at  | datetime  | not null              |   
| updated_at  | datetime  | not null              |   

* comments belong_to `users`
* comments belong_to `workouts`