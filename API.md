
POST /question
GET /question
GET /question/id
DET /question/id
PUT /question/id
PUT /question/id?action=skip
PUT /question/id?action=answer

GET /answer
GET /answer/id
DET /answer/id
PUT /answer/id
PUT /answer/id?action=skip
PUT /answer/id?action=review


GET /review
GET /review/id
DET /review/id
PUT /review/id
PUT /answer/id?action=dislike
PUT /answer/id?action=like


GET /me
GET /me/question
GET /me/answer
GET /me/review
PUT /me


POST /user/signup
POST /user/login
POST /user/logout