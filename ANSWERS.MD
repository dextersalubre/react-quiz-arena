# React Quiz Arena: Answers

Name:
GitHub username:

## Part B · Predict, then run
Write each answer BEFORE you run the code. Do not change an answer after you run it:
a wrong prediction with a correct explanation of what really happened still earns 1 point.

P1:B, Because the application is running on react strict mode. Actually: The double request for questions.json is caused by React Strict Mode in your development environment, which intentionally mounts components twice to identify side effect.

P2:B, Because it could not fetch the questions.json. Actually: If I misspell questions.json, the fetch call will fail with a 404 Not Found response. In my code, the if (!res.
ok) check will detect this failure and throw an error, triggering the catch block to set the status to 'error' and display the "Could not load the questions." message in the UI.

P3:C, because of the mispelling the screen goes blank because the typo triggers an unhandled error that crashes the React component tree. Actually: since my reducer doesnt recognize "strat" it throws an error and makes the page go blank.

P4:A, because the correct answer index is 1 and B turns green. you earn zero points. Actually:answered wrong so the correct answered turn green and my answer turn red

P5:B, because the Next button receives focus, and no error occurs.

P6:B, because timer unmounts on the finish screen, and React runs its cleanup function to clearInterval.

P7: B, because StrictMode runs a setup-cleanup setup cycle, but the first interval is cleared, so one interval remains and ticks once per real second.

P8:B, because each call to useLocalStorage creates its own state. A new localStorage write does not automatically update the other component until it re-renders and reads it again.
P9:
P10:

## Part C · Bug hunt
For each bug: what you saw, why it happened, and how you fixed it.

Bug 1:
Bug 2:
Bug 3:
Bug 4:
Bug 5:
