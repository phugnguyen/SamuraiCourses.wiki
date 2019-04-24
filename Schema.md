### `users`
id 
username
email
password_digest
session_token
created_at
updated_at

### `saved_schedules` Joins Table
id
user_id
course_id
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