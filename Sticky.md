As with all function files in your javascript application file reference to any of the geff js files required - **ensuring that it is after reference to jquery**:

```js
//= require geff/sticky
```

After this make sure you include reference to the function in your `public.js` file in a document ready function.

```js
$('.sticky_cont').sticky();
```

This is a basic sticky nav (or anything you may want to stick) functionality. It needs some further testing but the main feature of it is that it allows you to simply stick something to the screen without effecting anything else. To avoid a jump in the page the sticky element needs to be contained in the `.sticky_cont` class. Then the thing you want to stick needs to be given the child class of `sticky_inner`. What this does is to force the container to take on the height of its child, so when the child becomes fixed to screen, it doesn't push all elements up causing that jump. Have a look at the HAML below for an example, obviously again this doesn't just have to be a nav it can be anything.

```haml
.sticky_cont
  %nav.sticky_inner
    The content of your nav goes here. 
```