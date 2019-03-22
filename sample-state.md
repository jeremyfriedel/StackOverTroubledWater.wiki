# Sample State

```js
{
  entities: {
    questions: {
      1: {
        id: 1,
        title: "fly?",
        body: "how can i fly?",
        authorId: 1,
        answerId: [2]

      },
      2: {
        id: 2,
        title: "red?",
        body: "what is red?",
        authorId: 2,
        answerId: [1]
      },
    },
    answers: {
      1: {
        id: 1,
        body: "jump",
        questionId: 1,
        authorId: 2,
        likerIds: [1, 2],
        dislikerIds: [1, 2]
      },
      2: {
        id: 2,
        body: "a color",
        questionId: 2,
        authorId: 2,
        likerIds: [],
        dislikerIds: [1, 2]
      },
    },
    users: {
      1: {
        id: 1,
        username: "bread",
        authoredQuestionIds: [1, 2],
        authoredAnswerIds: [2],
        likedAnswerIds: [1],
        dislikedAnswerIds: [1]
      },
      2: {
        id: 2,
        username: "corn",
        authoredQuestionIds: [1],
        authoredAnswerIds: [2],
        likedAnswerIds: [1, 2],
        dislikedAnswerIds: [1]
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Invalid username or password"],
    questionFormBody: ["Question body cannot be blank"],
    questionFormTitle: ["Question title cannot be blank"],
    answerForm: ["Answer body cannot be blank"],

  },
  session: { currentUserId: 42 }
}
```