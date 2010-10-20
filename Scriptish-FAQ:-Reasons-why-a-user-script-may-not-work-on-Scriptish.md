Most user scripts that work on Greasemonkey or Google Chrome will work on Scriptish, there are a few rare exceptions however, and those are listed below.

# Known reasons why a user script may not work on Scriptish
## No @match or @include defined

When no `@match` or `@include` is defined for a user script, then Greasemonkey defaults to running the script on every page (ie: `@include *`), Scriptish's default is to not run the script on any page.

This means that if you want to install a script without a `@match` or `@include` then the short term fix is to install the script, then edit it's [[metadata block|Scriptish Manual: Metadata Block]]. The long term solution is to politely bug the author to enhance their metadata.

## @require had a return statement not in a function

Google Chrome does not support `@require` so scripts that work on it are not an issue, but Greasemonkey does support `@require`, and it combines all `@require` code and user script code and sticks it in to a anonymous self executing function (ie: `(function(){..your code here..})()`) which means that any script included by `@require` can have a return statement not in a function without causing an error.

The downside of Greasemonkey's code wrapping described above is that when an error occurs after the code is evaluated (meaning an error occurring in an event handler, or a setTimeout, etc..) then the error displayed in the error console will not have the correct line number or file name of where the error occurred. Scriptish corrects the error handling issue but at the expense of allowing `@require` code to have return statements not in a function (which is a bad idea anyway).

The only way to install a script with this problem is to change the script's source, you can do so manually for the short term, but share you're progress for a long term solution.

Note: Scriptish will still work if the user script's source itself has a return statement not in a function, but that is still not a good practice.

## @require code overwrites a global

If a `@require` script attempts define a global like so:
```javascript
scrollTo = function() {
  // ...
};
```
Then Scriptish has the same problem as for return statements not in a function, described above.

Note: Scriptish will still work if the user script's source itself attempts to overwrite `scrollTo` like in the example above, but that is also not a good practice.

# What to do if the reason is not listed above?

If the reasons above do not appear to explain why a user script that you've found or written does not work on Scriptish, then please [open a issue in the issue tracker](http://github.com/erikvold/scriptish/issues).