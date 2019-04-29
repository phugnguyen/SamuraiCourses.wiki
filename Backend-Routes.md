[Home](https://github.com/phugnguyen/SamuraiCourses/wiki)

## HTML
* `GET` `/` `StaticPagesController#root`

## API Endpoints
### users
* `GET /api/users` - returns id and username for each User for the User Search feature
* `POST /api/users` - sign up
* `GET /api/user/:id` - returns information and saved_schedules of the User

### session
* `POST /api/session` - log in 
* `DELETE /api/session` - log out

## courses
* `GET /api/courses/:quarter` - returns all the classes for that quarter
* `GET /api/courses/:quarter/:category` - returns all classes within a specific category (like PHILOSOPHY)

## saved_schedules
* `GET /api/saved_schedules` - returns all the saved schedules with user_id
* `POST /api/saved_schedules` - saves a schedule with a user_id
