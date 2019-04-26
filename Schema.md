### `users`
| Name            | Data type | Details        |
|-----------------|-----------|----------------|
| id              | int       | not null, uniq |
| username        | string    | not null, uniq |
| email           | string    | not null, uniq |
| password_digest | string    | not null       |
| session_token   | string    | not null, uniq |
| created_at      | date      | not null       |
| updated_at      | date      | not null       |

### `schedules` 
| Name       | Data type | Details        |
|------------|-----------|----------------|
| id         | int       | not null, uniq |
| user_id    | int       | not null       |
| created_at | date      | not null       |
| updated_at | date      | not null       |

### `courses`
| Name            | Data type | Details        |
|-----------------|-----------|----------------|
| id              | int       | not null, uniq |
| session        | int    | not null |
|time | string | not null |
|location| string | not null|
|instructor| string|
|units| int|
|enrolled| string|
|GE requirement| string|
|created_at|date|not null|
|updated_at|date|not null|


### `scheduled_courses` joins table
| Name       | Data type | Details        |
|------------|-----------|----------------|
| id         | int       | not null, uniq |
| course_id    | int       | not null       |
|schedule_id| int | not null|
| created_at | date      | not null       |
| updated_at | date      | not null       |