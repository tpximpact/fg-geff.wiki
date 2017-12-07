## Forms

There are some basic styles for forms, similar to buttons, most of it is stripping out weird browser stylings and cleaning it up, making sure spacings are regular etc.

`#{$all-text-inputs}` is another useful helper for styling all text based inputs, which are currently set to 50% width on desktop - this may be important to change if you do not want it in your project. Alongside this there is a helper class, `.full_width_inputs` if there is occasionally a single input that you want to be full width:

```scss
.full_width_inputs {
  #{$all-text-inputs} {
    @include desktop {
      width: 100%;
    }
  }
}
```

## Simple Form

We often use the Rails gem [Simple-Form](https://github.com/plataformatec/simple_form) for forms, and after running into the same issues regularly with it GEFF came in to save the day by having some dedicated styles specifically for these issues.

For example one of the problems are that hints and errors often are unstyled and appear beneath the input, causing it to look like it is attached to the element below rather than above and messing with the visual hierarchy. Using these styles we automatically drop the size down, colour them and set them to italics. I also was annoyed that simple forms core feedback often does not have a capital letter at the start, so that is sorted here too.

```scss
.simple_form {
  span.error, span.hint {
    font-size: 75%;
    margin-top: ($small-spacing*-1);
    display: block;
    margin-bottom: $small-spacing;
    color: $negative-color;

    &:first-letter {
      text-transform: capitalize;
    }
  }
  span.hint {
    font-style: italic;
    color: $black;
  }
  .error_notification {
    font-weight: bold;
    color: $negative-color;
    margin-bottom: $small-spacing;
  }
  .field_with_errors {
    #{$all-text-inputs} {
      border-color: rgba($negative-color, 0.4);
    }
  }
  .actions {
    margin-top: $base-spacing;
  }
}


```