## Users:

1. candidate - submits responses
2. author - can write scenarios
3. assessor - can see candidate submissions, reports etc.
4. psychologist - eg Becky
5. administrator

## Attempt

Each attempt is characterised by: candidate-id, exam-id, question-number, timestamp, and efficacy (ie best and worst) correlating to a candidate submission option of A, B, C or D.

## Exam
Exam (not questionnaire, test, etc). 
Each `exam` has an `examId` and `title`, and contains an array of `scenarios`. 
Eg
```js
{
  title: "Zoo Keeper",
  examId: "1"
  scenarios: [
    {
      situation: "q1_scenario_text",
      judgements: [
        "q1_opt_text_A",
        "q1_opt_text_B",
        "q1_opt_text_C",
        "q1_opt_text_D"
      ],
      best: x1, 
      worst: y1,
    },
    {
      situation: "q2_scenario_text",
      judgements: [
        "q2_opt_text_A",
        "q2_opt_text_B",
        "q2_opt_text_C",
        "q2_opt_text_D"
      ],
      best: x2, 
      worst: y2
    }
  ]
}
```
where x1, y1, x2 and y2 can take a value of 0, 1, 2 or 3 which correlates directly with the judgement options A, B, C or D.

## Scenarios
An `exam` is made up from an array of scenarios, each containing a `situation` text, and a `judgements` array, and an ideal `best` response and an ideal `worst` response. 

eg
```js
scenarios: [
  {
    situation: "q1_scenario_text",
    judgements: [
      "q1_opt_text_A",
      "q1_opt_text_B",
      "q1_opt_text_C",
      "q1_opt_text_D"
    ],
    best: x1, 
    worst: y1,
  },
  ...
]
```

## Situation
A `situation` is a string describing a realistic situation requiring judgement that appears within each element of the scenarios array.

## Judgements
The `judgements` comprise an array of four strings describing four possible responses to a given situation, eg 
```js
judgements: [
  "q1_opt_text_A",
  "q1_opt_text_B",
  "q1_opt_text_C",
  "q1_opt_text_D"
]
```

## Rubric
Authors prescribe ideal candidate responses in a `rubric` as `best: number` and/or `worst: number` key-value pairs, eg
```js
[{ best: number, worst: number }, ...]
```
`best` and `worst` keys can hold a value of either 0, 1, 2 or 3 which correlate directly to the judgement option A, B, C or D.
Any individual judgement option (A, B, C or D) may represent either an ideal best or an ideal worst option, but not both. 
In the `rubric` array each element must identify an ideal best or an ideal worst judgement, but not necessarily both. 
The index of each object in the `rubric` array matches the corresponding index of the appropriate `situation` in the `scenarios` array.

## Candidate submission
Candidate's responses to each situation in an exam are arrayed as a list of key-value pairs for `best` and `worst` with an `ip` and a `timestamp` from the moment they submit their responses.
eg
```js
submission: [{ best: number, worst: number, timestamp: string, ip: string }, ...]
```

