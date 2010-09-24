## Description

`GM_notification` will open a Growl style notification for the user. The notification's title will be the name of your user script, and the icon used will either be a provided @icon, or it will be Scriptish's icon.

## Arguments

### `String` msg

A message to send to the user.

## Example:

```javascript
GM_notification('I just did some work for you automatically, you are welcome ;p');
```