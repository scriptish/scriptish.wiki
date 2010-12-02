## Description

`GM_notification` will open a Growl-styled notification for the user. The notification's title will be the name of your user script, and the icon (in order of priority) will be: the `img` argument, the script's @icon image, or Scriptish's default icon.

## Arguments

### `String` msg

The message sent to the user.

### `String` title

The title for the notification.  The default value is the user script's name.

### `String` img

The URL of an image to use for the notification.  If not specified the default image will either be the script's @icon, or Scriptish's default icon.

### `Function` callback

A callback function triggered when the user clicks on the notification.

## Returns

`undefined`

## Examples

```javascript
GM_notification("I just did some work for you automatically, you're welcome ;p");
```

```javascript
GM_notification("Analysis complete!", "Computer", null, function() {/*do something here*/});
```