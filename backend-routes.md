# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `questions`
+ `GET /api/questions` - returns questions
+ `GET /api/questions/:id` - returns question
+ `POST /api/questions` - creates a question
+ `PATCH /api/questions/:id` - edit a question
+ `DELETE /api/questions/:id` - remove a question

### `answers`
+ `GET `/api/:answers_id/` - returns answers
+ `GET `/api/:answers_id/:id` - returns answer
+ `POST `/api/answers/` - creates a answer
+ `PATCH `/api/:answers_id/:id` - edit a answer
+ `DELETE `/api/:answers_id/:id` - remove a answer



### `likes`
+ `POST `/api/chirps/:question_id/likes` - like a question
+ `DELETE `/api/chirps/:question_id/likes` - unlike a question
+ `POST `/api/chirps/:question_id/dislikes` - dislike a question
+ `DELETE `/api/chirps/:question_id/likes` - undislike a question


