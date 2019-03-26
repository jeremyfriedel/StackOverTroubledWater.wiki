# Sample State

```js
{
  entities: {
    questions: {
      1: {
        id: 1,
        title: "Fly?",
        body: "How can i fly?",
        authorId: 1,
        answerId: [2]
        voteTotal: 22
      },
      2: {
        id: 2,
        title: "Red?",
        body: "What is red?",
        authorId: 2,
        answerId: [1]
        voteTotal: 43
      },
    },
    answers: {
      1: {
        id: 1,
        body: "Jump",
        questionId: 1,
        authorId: 4,
        likerIds: [1, 2],
        dislikerIds: []
        voteTotal: 63
      },
      2: {
        id: 2,
        body: "A color",
        questionId: 2,
        authorId: 3,
        likerIds: [],
        dislikerIds: [1, 2]
        voteTotal: 27
      },
    },
    users: {
      1: {
        id: 1,
        username: "wise_programmer",
        authoredQuestionIds: [1, 2],
        authoredAnswerIds: [2],
        likedAnswerIds: [1],
        dislikedAnswerIds: [2]
      },
      2: {
        id: 2,
        username: "helpful_engineer",
        authoredQuestionIds: [1],
        authoredAnswerIds: [2],
        likedAnswerIds: [1, 2],
        dislikedAnswerIds: [2]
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