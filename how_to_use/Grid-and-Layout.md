## Grids

We are using Neat as our lightweight and flexible grid framework. Alongside this GEFF has helper classes that create a basic layout option that can be used simply and quickly. 

If you want to customise your own grids rather than using the core classes then it is super easy to do so, just follow the instructions in the [documentation](https://neat.bourbon.io/docs/latest/) and [examples](https://neat.bourbon.io/examples/) of Neat (I personally find the examples easier to follow, but the documentation allows you to fully understand how to edit everything in the grid, even down the the guttering or the number of columns).

We are using a grid of 12 columns with a 10px gutter as standard, however this can easily be changed in the variables override file.

```scss
$mobile_grid: (
  columns: 12,
  gutter: 10px,
);
```

A basic grid can easily be achieved using the classes within GEFF. `.container` is a standard container class that should be used to contain any set of grids. If you want to use a different structure to this then you just have to use Neat's mixin `@include grid-container` on your container div.

```scss
.container {
  @include grid-container;
  margin: 0 auto;
  padding: $container-padding/2;

  @include desktop {
    padding: $container-padding;
    max-width: $desktop-width + 120;
  }

  @include hd-desktop {
    max-width: $hd-desktop-width - 140;
  }
}
```

A standard example could be something like this:


```haml
.container
  .full_width
    Full width content

  .half
    half width content
  .half
    2nd half width content

  .third
    33% width content
  .third
    2nd 33% half width content
  .third
    3rd 33% width content

  .quarter
    25% 25% width content
  .quarter
    2nd 25% width content
  .quarter
    3rd 25% half width content
  .quarter
    4th 25% width content
```

Container also has a set of automatically restricted widths at desktop and then HD desktop screen sizes. So **importantly** if you are wanting to create a full width image or coloured background with a grid on top of it, then this div would go on the outside of the container. For example:

```haml
.colour_block
  .container
    .full_width
      Full width content
    .half
      half width content
    .half
      2nd half width content
```

In this example we also take advantage of our set of helpers for regularly used grid sizes. We have `.full_width` used for 12 column grids - this is important because if you want to just take advantage of the other sizes of grids, **all full width content will need to go inside one of these divs to ensure the content is all inline.** It is rather self explanatory, `.half` is used for 6 columns, then `.third` and `.quarter` you can probably guess.

```scss
.full_width { // 12 column
  @include grid-column(12, $mobile_grid);

  @include desktop {
    @include grid-column(12);
  }
}
.half { // 6 column
  @include grid-column(12, $mobile_grid);

  @include desktop {
    @include grid-column(6);
  }
}
.third { // 4 column
  @include grid-column(12, $mobile_grid);

  @include desktop {
    @include grid-column(4);
  }
}
.quarter { // 3 column
  @include grid-column(12, $mobile_grid);

  @include desktop {
    @include grid-column(3);
  }
}
```
Another important aspect to these helpers is that they assume they are only being used on desktop sizes, on mobile views these will automatically fill the screen. If you need to have a grid that is say for example 50% on mobile, I would advise creating your own class in the project you are on, you could easily do so using something like this:

```scss
.mobile_half {
	@include grid-column(6);
}
```

Another important helper is `.inner_container` - this should be used then you want to create a grid within a grid, instead of `.container`. The reason for this is that it includes the grid-collapse mixin which strips out the automated margins.

```scss
.inner_container {
  @include grid-collapse;
  @include grid-container;
}
```

## Layout Helpers

GEFF has many other helper classes that can be used quickly and easily in the markup.

If you need to hide content, you can easily give it the class `.hidden`, this allows for really easily taking advantage of JavaScript to toggle the hidden class in order to show and hide content.

```scss
.hidden {
  display: none;
}
```

We also have the use of individual helpers to hide content contextually depending on screen size, most useful if you have something that only needs to be seen on mobile, or vice versa.

```scss
.no_mobile {
  @include mobile {
    display: none;
  }
}
.no_tablet {
  @include tablet {
    display: none;
  }
}
.no_desktop {
  @include desktop {
    display: none;
  }
}
.no_hd_desktop {
  @include hd-desktop {
    display: none;
  }
}
```

If you need to quickly move content to the right there are two helpers; `.align_right` for aligning text - for example I have used it recently on the right section of a header. Or `.right` which can be used to float content to the right. Of course you can also just style the individual elements rather than using these classes if you prefer.

```scss
.align_right {
  text-align: right;
}

.right {
  float: right;
}
```

