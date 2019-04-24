### `users`
id 
username
email
password_digest
session_token
created_at
updated_at

### `schedules` 
id
user_id
created_at
updated_at

### `courses`
id
session 
time 
location 
instructor 
units 
enrolled 
general education requirement?
created_at
updated_at

### `scheduled_courses` joins table
courses belong to many schedules
schedules can have many classes
course_id
schedule_id
created_at
updated_at