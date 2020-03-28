# Candidate's web app API calls

Candidates answer questions on a webpage that reads candidate-id and exam-id from email link.
eg `http://example.com/sjt/{examId}?idToken={userIdToken}`

All requests will have http header `idToken` set to `userIdToken`

The page will GET exam in progress from

> sjt-backend/exams/${examId}/

> sjt-backend/candidates/current-scenario/${examId}/

> sjt-backend/candidates/${userIdToken}/

by sending candidate-id and exam-id to receive
``candidate_name: string``
``current_question: number``
and array of exam situation texts each with 4 option texts, see 
["Exams" in Naming-of-entities](https://github.com/martinmphil/judgement_tests/wiki/Naming-of-entities#exam).


This webpage then sets the exam paper, sets question number, and calculates exam length (ie total number of questions). 

For each scenario/question the candidates POST their answers to
> sjt-backend/candidates/submissions/${examId}/${questionNumber - 1}/

with candidate-id encoded in the header and exam-id in the URL,
and the body containing a simple integer 2-tuple
`{ best, worst }`
ie
`{ best: x, worst: y }`
where x and y are either 0, 1, 2 or 3 for options A, B, C and D respectively. 