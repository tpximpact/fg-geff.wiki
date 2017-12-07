## Media Sizings

If you have already read the [Grid and Layout](Grid-and-Layout) page then you will have seen some of these in use. These are some of GEFF's most useful mixins. 

```scss
@mixin mobile {
  @media (min-width: 0) and (max-width: #{$tablet-width - 1px}) {
    @content;
  }
}

@mixin tablet {
  @media (min-width: #{$tablet-width}) and (max-width: #{$desktop-width - 1px}) {
    @content;
  }
}

@mixin mob_tab {
  @media (min-width: 0) and (max-width: #{$desktop-width - 1px}) {
    @content;
  }
}

@mixin desktop {
  @media (min-width: #{$desktop-width}) {
    @content;
  }
}

@mixin hd-desktop {
  @media (min-width: #{$hd-desktop-width}) {
    @content;
  }
}
```

Basically if you want to style something and customise the styles for particular screen sizes, which you will always usually have to, then you can easily just include one of these mixins, which takes the screen sizes defined in variables, and creates an @media query for it. Generally you shouldn't have to use the mobile mixin because you will be designing mobile first, however it is there for those occasional issues that just need fixing.

Lets do an example. Lets say you are designing an amazingly beautiful website, in which the client has decided it would be a great idea for the website blocks to change colours dynamically depending on what screen size you are on. You obviously agreed whole heartedly with this idea, amazed at the clients ingenious creativity.

You have a block of content which the client would like to run through the rainbow on the background colour depending on what screen size you are on. Here is your content:

```haml
#rainbow // we have this containing the .container so that the colour will fill the width of the website.
  .container
    .full_width
      %h2 This is our Rainbow website!
    .half
      %p Take a look at this website on all different screen sizes to see the rainbow colours!
    .half
      =image_tag("beautiful_rainbow_picture") // another useful part of GEFF is that all images have a max-width as standard of 100% so it will not break out of this 6 column 
```

Here is how you style it using GEFFs media mixins:

```scss
#rainbow {
	background-color: red; // mobile first - the first colour is red and styled directly onto the container's container
	
  @include tablet {
    background-color: yellow; // we are skipping orange because we don't have enough for all the colours!
  }
	
  @include desktop {
    background-color: green;
  }	
	
  @include hd-desktop {
    background-color: blue;
  }	
}
```

As you can see this can become super useful, especially in keeping all the styles for one element/component within a single tree of style. 

`@include mob_tab` is one slightly different, but also useful mixin, it allows you to add unique styles directly to both tablet and mobile sizes rather than one or the other.