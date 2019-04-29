[Home](https://github.com/phugnguyen/SamuraiCourses/wiki)

### `users`
| Name            | Data type | Details        |
|-----------------|-----------|----------------|
| id              | int       | primary key, not null, uniq |
| username        | string    | not null, uniq |
| email           | string    | not null, uniq |
| password_digest | string    | not null       |
| session_token   | string    | not null, uniq |
| created_at      | date      | not null       |
| updated_at      | date      | not null       |
* add index id
* add index session_token
### `schedules` 
| Name       | Data type | Details        |
|------------|-----------|----------------|
| id         | int       | primary key, not null, uniq |
| user_id    | int       | foreign key, not null       |
| created_at | date      | not null       |
| updated_at | date      | not null       |
* add index user_id
* add index id

### `courses`
| Name            | Data type | Details        |
|-----------------|-----------|----------------|
| id              | int       | primary key, not null, uniq |
| session        | int    | not null |
|time | string | not null |
|location| string | not null|
|instructor| string|
|units| int|
|enrolled| string|
|GE requirement| string|
|parent_course_id| int| foreign key |
|created_at|date|not null|
|updated_at|date|not null|
* add index id
* add index parent_course_id


### `scheduled_courses` joins table
| Name       | Data type | Details        |
|------------|-----------|----------------|
| id         | int       | not null, uniq |
| course_id    | int       | foreign key, not null|
|schedule_id| int | foreign key, not null|
| created_at | date      | not null       |
| updated_at | date      | not null       |
* add index course_id
* add index schedule_id
* add index id