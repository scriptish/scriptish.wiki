When two scripts conflict (ie: one script causes another to no longer work), it may be because one of the two scripts so drastically changes a page that the other script is no longer relevant, in which case a user should obviously remove one of the two scripts; otherwise there is a script conflict which needs to be dealt with one of the following ways:

1. Rewrite the code; ask if one or both of the scripts be written in a way that renders the conflict null.
2. Use `@priority`; this value allows you to alter the execution order of user scripts, and changing the order may help.
3. Use `@run-at`; This should be considered in part 1, in GM-world this DNE so authors could not use, so they may not be using it when they should, but using it in a way that works for GM may be tricky depending on the user script.
4. Use `@delay`; adding a delay to your script can have a similar effect as using `@priority` or `@run-at` in that it changes the order in which scripts are executed, but I only recommend using it as a last resort if you don't need it for a specific reason.
