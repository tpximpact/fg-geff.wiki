As with all function files in your javascript application file reference to any of the geff js files required - **ensuring that it is after reference to jquery**:

```js
//= require geff/accordion
```

After this make sure you include reference to the function in your `public.js` file in a document ready function. You can use the regular call for this, or if you have multiple accordions in one page and you want each accordion to act individually then use this:

```js
$('.accordion').each(function() { $(this).accordion() });
```

This is a very basic accordion function, and is run in only a few lines of code. It essentially hides all .accord-cont that are children of the chosen .accordion div, if one of the accordions is clicked - it will be revealed and all others hidden.

If you want one (or more) of the contents to be revealed on page load add the class '.default' to the .accord-cont div. 


```haml
.accordion
  .accord-single
    .accord-toggle
      The clickable title of the accordion goes here
    .accord-cont
      The main content that is hidden and will be revealed goes here. If you want one of the accordion to be open on page load, us the class '.default' on this div.
  .accord-single
    .accord-toggle
      The clickable title of the accordion goes here
    .accord-cont
      The main content that is hidden and will be revealed goes here. If you want one of the accordion to be open on page load, us the class '.default' on this div.
  .accord-single
    .accord-toggle
      The clickable title of the accordion goes here
    .accord-cont
      The main content that is hidden and will be revealed goes here. If you want one of the accordion to be open on page load, us the class '.default' on this div.
```