As with all function files in your javascript application file reference to any of the geff js files required - **ensuring that it is after reference to jquery**:

```js
//= require geff/auto-fit-image
```

After this make sure you include reference to the function in your `public.js` file in a document ready function.

```js
$('.auto_fit_image').autoFitImage();
```

The auto fit image function is here to allow you to contain any image within a container efficiently. Don't you just hate it when you build a website which allows people to add in images such as profile or case study image, and then the user decides to add in a portrait photo which you have not tested or expected, because why are photos ever in portrait?! Well in todays smartphone environment this is only going to become more common place. Luckily auto-fit-image is here to help!

In order for this to work, you just need to simply add the class `.auto_fit_image` to any image **the image HAS to be inside a div that has overflow set to hidden and the image should not have any style on in - in particular width should be max-100% and height auto**. This function will detect if the image is portrait or landscape, and then appropriately set height or width to 100% and the other to auto. It will also set a negative margin for the overlap putting the image into its central point. 

This option can be customised from just being in the centre. If you set a data attribute for `align` on the image to be either 'left', 'top', 'right' or 'bottom' it will align the image to each of these alignments.

Now this is not perfect and if we want to develop this further the code could do with a bit of refactoring, and we could possibly add in more options for the alignment. This also needs fully testing on all container sizes. 

I have also found that placing the call to the function within `$(window).load(function() {` helps to improve issues related to images not loading before js, but we could do with a better solution to this.

```js
$.fn.autoFitImage = function() {
  if (this.length === 0) { return false; }

  $('.auto_fit_image').each(function() {
    var width = $(this).width();
    var height = $(this).height();

    if(width != height) {
      if (width > height) {
        $(this).height('100%').css('max-width', 'none');
        var overlap = $(this).width() - $(this).parent().width();
        $(this).css('margin-left', (overlap/2)*-1);
      } else {
        var overlap = $(this).height() - $(this).parent().height();
        $(this).css('margin-top', (overlap/2)*-1);
      }
    }
  });
};
```