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

P4:A. The option text "A string of HTML" is index 0, but the correct answer is index 1. In optionClass, the correct option goes green (teal), the one the student picked goes red, and the others dim. The score doesn't change. Expect 0 / 120, with one red option, one green option, and two faded ones. Must mention: both the picked and the correct option get colored, and no points are awarded.

P5:B. The click handler fires before React re-renders, so the Next button isn't in the DOM yet and nextRef.current is still null. Expect Next to appear and the Console to show a TypeError about null. If the useEffect is still in the file, the effect focuses Next afterward. Must mention: the ref is null inside the handler itself. See the grading note below.

P6:B. When status becomes 'finished', App stops rendering <Timer>, and React runs the effect's cleanup, which calls clearInterval(id). Expect the timer to stop once the finish screen shows. Must mention: unmounting triggers the cleanup.

P7: B. Strict Mode runs the effect twice, and without a cleanup the first interval never gets cleared. Both intervals dispatch 'tick' every second. Expect the clock to drop 2 seconds per real second. Must mention: two intervals are running at once.

P8:A custom hook shares logic, not state. Each call gets its own useState, and localStorage is only read on that component's first render. Expect the other component not to update immediately. It would only pick up the new score if it remounted, for example after a refresh. Must mention: each hook call has separate state.

P9:C. Three key presses cause 3 renders of FinishScreen and Leaderboard, and Strict Mode doubles each one, so 3 × 2 = 6. Expect "sorting" logged 6 times, with the duplicates possibly dimmed or grouped under a count. If React DevTools hides the second Strict Mode logs, students will see 3. Must mention: one render per key press, doubled by Strict Mode.
P10:B. Header sits outside the provider, so useContext returns the default value, null, and destructuring difficulty from null throws an error. Expect a blank page, with the Console reporting it can't read or destructure difficulty of null. Must mention: outside the provider the value is null.

## Part C · Bug hunt
For each bug: what you saw, why it happened, and how you fixed it.

Bug 1:
Bug 2:
Bug 3:
Bug 4:
Bug 5:
