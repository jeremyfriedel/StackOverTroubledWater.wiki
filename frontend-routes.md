## Frontend Routes
Our components are organized as follows:
+ `Root`
  + `App`
    + `NavBar`
    + (main component goes here)
    + `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

+ `/`
  + `Home`
+ `/login`
  + `SessionForm`
+ `/signup`
  + `SessionForm`
+ `/questions`
  + `QuestionIndex`
    + `QuestionIndexItem`
+ `/Questions/new`
  + `QuestionsForm`
+ `/Questions/:questionsId`
  + `QuestionsShow`
    + `AnswerShow`
+ `/Questions/:questionsId/edit`
  + `QuestionsForm`
+ `/question/:questionsId/new`
  + `AnswersForm`
+ `/question/:questionsId/:answerId/edit`
  + `AnswersForm`