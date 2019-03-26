## Frontend Routes
Our components are organized as follows:
+ `Root`
  + `App`
    + `NavBar (including search bar)`
    + (switch component)
    + `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

+ `/`
  + `Home`
+ `/search`
  + `Search`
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
    + `QuestionsForm`
    + `AnswerShow`
    + `AnswersForm`