As with all function files in your javascript application file reference to any of the geff js files required - **ensuring that it is after reference to jquery**:

```js
//= require geff/touch-to-dial
```

After this make sure you include reference to the function in your `public.js` file in a document ready function.

```js
$('.touch_to_dial').touchToDial();
```

This functionality converts a regular text phone number into a clickable link for a phone number but only on touch devices. Just add the phone number into a span with the class .touch_to_dial and jQuery will do the rest.


```haml
%span.touch_to_dial 01234 567890
```
or
```haml
%span.touch_to_dial=user.phone_number
```
etc