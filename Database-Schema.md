[Home](https://github.com/phugnguyen/SamuraiCourses/wiki)

### `users`
| Name            | Data type | Details        |
|-----------------|-----------|----------------|
| id              | int       | primary key |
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
| id         | int       | primary key |
| user_id    | int       | foreign key, not null       |
| created_at | date      | not null       |
| updated_at | date      | not null       |
* add index user_id
* add index id

### `courses`
| Name            | Data type | Details        |
|-----------------|-----------|----------------|
| id              | int       | primary key|
| session        | int    | not null |
|time | string | not null |
|location| string | not null|
|instructor| string|
|units| int|
|enrolled| string|
|ge_requirement| string|
|parent_course_id| int| foreign key |
|created_at|date|not null|
|updated_at|date|not null|
* add index id
* add index parent_course_id


### `scheduled_courses` joins table
| Name       | Data type | Details        |
|------------|-----------|----------------|
| id         | int       | primary key|
| course_id    | int       | foreign key, not null|
|schedule_id| int | foreign key, not null|
| created_at | date      | not null       |
| updated_at | date      | not null       |
* add index course_id
* add index schedule_id
* add index id

### `schools`
| Name       | Data type | Details        |
|------------|-----------|----------------|
| id         | int       | primary key|
| name | string | not null |
| created_at | date      | not null       |
| updated_at | date      | not null       |