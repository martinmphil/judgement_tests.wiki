# Candidate's web app API calls

Candidates answer questions on a webpage that reads candidate id and exam id from email link.
eg `http://example.com/sjt/{examId}?idToken={candidateToken}`

All requests will have http header `candidate-token` set to `candidateToken`

The page will GET exam in progress from

> sjt-backend/exams/${examId}/

> sjt-backend/candidates/current-question/${examId}/

> sjt-backend/candidates/${userIdToken}/

by sending candidate id and exam id to receive
``candidate_name: string``
``current_question: number``
and array of exam scenario texts each with 4 option texts:
```js
[
  {
    answers: [
      "q1_opt_text_A",
      "q1_opt_text_B",
      "q1_opt_text_C",
      "q1_opt_text_D"
    ],
    question: "q1_scenario_text"
  },
  {
    answers: [
      "q2_opt_text_A,
      "q2_opt_text_B",
      "q2_opt_text_C",
      "q2_opt_text_D"
    ],
    question: "q2_scenario_text"
  }
]
``` 

This webpage then sets the exam paper, sets question number, and calculates exam length (ie total number of questions). 

For each scenario/question the candidates POST their answers to
> sjt-backend/candidates/answers/${examId}/${questionNumber - 1}/

with candidate id encoded in the header and exam id in the URL,
and the body containing a simple integer 2-tuple
`{ best, worst }`
ie
`{ best: x, worst: y }`
where x and y are either 1, 2, 3, or 4 for options a, b, c and d respectively. 