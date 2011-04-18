Since Scriptish implemented `@run-at` it was clear that providing UI for sorting scripts by 'execution order' was no longer a good idea, because a user only had two reasons for using the old Greasemonkey 0.8 script sorting UI:

1. Grouping user scripts by name.
2. Moving script A before script B because script A or B didn't work when A ran after B.

For #1: the new Extension Manager (EM) provided in Firefox provides different sorting types, and Scriptish may add more if users want them, then they can create issues for them. However, there is not drag and drop sorting in the EM for extensions and there never was, and Scriptish will not be adding this functionality (a 3rd party extension still can though).

For #2: This is the part that doesn't make any sense now that `@run-at` was introduced. If script A is `@run-at document-start` and script B is `@run-at document-idle` or uses `@delay`, then switching the order of the two scripts will do absolutely nothing. Also sorting by 'execution order' cannot be done since how does one sort script A which is `@run-at document-idle` and `@run-at document-end` with `@delay 1` ? it cannot be done without making arbitrary decisions.