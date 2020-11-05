## Candidate app
'GET current scenario endpoint' used to define all aspects of the current question, including situation text and judgment options. 

As a trade off, this approach might require momentarily dropping the screen into a loading state for users on slow connections, cf React suspense.

## Author app
Use context, or App-level "examId" property, to set exam number across whole app.

Module ConfigAssessor.tsx
```
import backend
import Auth

export fn(base_url=backend, path, verb='GET', JWT=Auth) {return fetch}
```