# Session 2 Reflection

## Q1. How do Issues and pull requests together support change control?
The Issue records why a change is needed and what counts as done, and the pull request carries the actual change and the review discussion. Linking them with "Closes #1" means anyone can trace a merged change back to its reason, and the issue closes automatically on merge. In my repository, issue #1, the branch issue-1-traceability-template and pull request #2 form one traceable chain.

## Q2. Why did the conflict in Part 4 happen, and how could a team reduce such conflicts?
branch-a and branch-b both started from the same base commit and changed the same line of conflict-demo.md in different ways, so Git could not decide which version was right. A team can reduce this by pulling often, keeping branches short-lived, working on different files or areas, and communicating who is changing what.

## Q3. What would be lost if people merged straight into main without a pull request?
There would be no review, so mistakes and stray files could reach main unnoticed. The reason for the change, the discussion and the link to the issue would also be lost, which makes the history harder to trace later. A pull request also keeps main stable by checking changes before they are merged.
