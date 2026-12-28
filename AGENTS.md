# Agent instructions

## Verification rules (5 rules)

1. Done means proven.
   Before you start, state the proof that will show the task is done.
   For this project the proof is the output of `npm test` and `npm run build`, and the map opened in a browser.
   Open the map with `npm run dev:server` and `npm run dev:client`, then go to http://localhost:5173 and sign in as the owner.
   If you cannot show the proof, write NOT VERIFIED and name what you did not check.
2. Use it like a user.
   After the tests pass, open the changed page in a browser and click each changed button and link.
   Save verification steps that you will need again as a script or a skill.
3. Do not grade your own work.
   For a non-trivial change, get a review from a fresh context before you report done.
   The Careful rigor review counts as this independent review for this project.
   Do not write a test that restates the implementation.
4. One-way doors need a human.
   Get explicit approval before a Railway production deploy.
   Get explicit approval before a change to production data, such as the `DATA_FILE` on the Railway volume.
   Get explicit approval before you send a message to a driver or an owner.
   Prefer archive or move over delete.
5. Corrections become checks.
   When a user corrects a mistake, or the same mistake occurs twice, propose a test, a lint rule, a hook, or a script that fails if it occurs again.
   Never use a code comment to excuse skipped work.
