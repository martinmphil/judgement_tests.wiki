## Users:

1. candidate - answers questions
2. author - can write questions, see answers, reports etc
3. assessor - - can see answers, reports etc
4. psychologist - eg Becky
5. administrator

## Attempt

Each attempt is characterised by: candidateId, examId, questionNumber, timestamp, and efficacy (ie best and worst) correlating to a candidate submission option of A,B,C or D.

## Exam
Exam (not questionnaire, test, etc). 
Each `exam` has an `examId` and `title`, and contains an array of `scenarios`. 
Eg
```js
{
  title: "Zoo Keeper",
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
An `exam` is made up from an array of scenarios, each containing a `situation` text, and an `judgements` array, and an ideal `best` response and an ideal `worst` response. 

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
A `situation` is a string describing a realistic situation requiring judgement that appears within each scenario.

## Judgements
The `judgements` are an array of four strings describing possible responses to a given situation, eg 
```js
judgements: [
  "q1_opt_text_A",
  "q1_opt_text_B",
  "q1_opt_text_C",
  "q1_opt_text_D"
]
```

## Rubric
Authors prescribe ideal candidate responses in a `rubric` as `best: number` and/or `worst: number`, where best and worst can take a value of either 0, 1, 2 or 3 which correlate directly to the judgement option A, B, C or D. Eg
```js
[{ best: number, worst: number }, ...]
```
The index of each object in the `rubric` matches the index of the corresponding `scenario` in an exam. 
Each individual `judgements` element can be either ideal best or ideal worst, but not both. 
In the Rubric each scenario must identify an ideal best or an ideal worst judgement, but not necessarily both. 

## Candidate submission
Candidates responses to an exam's array of situations are arrayed as a list of key-value pairs for `best` and `worst` from an `ip` and given a `timestamp` from the moment of they submit their responses.
eg
```js
submission: [{ best: number, worst: number, timestamp: string, ip: string }, ...]
```

