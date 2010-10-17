## Description

`GM_notification` will open a Growl style notification for the user. The notification's title will be the name of your user script, and the icon used will either be a provided @icon, or it will be Scriptish's icon.

## Arguments

### `String` msg

A message to send to the user.

### `String` title

A title for the notification, the default value is the user script's name.

### `String` img

The url of a image to use for the notification, the default image used is the user script's @icon image.

### `Function` callback

A callback function can be provided as well, it will only be called if the user clicks on the notification.

## Examples:

```javascript
GM_notification('I just did some work for you automatically, you're welcome ;p');
```

```javascript
GM_notification("Analysis complete!", "Computer", null, function() {/*do something here*/});
```