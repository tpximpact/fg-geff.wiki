## Buttons

GEFF provides a core styling for all you button needs. 
Usefully if you need to edit the styles of buttons just use the line `#{$all-buttons}` which will apply style to all types of buttons - think about when you try to style a set of buttons but then the submit ends up being styled completely differently, annoying right?

We also have the class `.button` for turning links or in fact anything you want into a button style.

As a base GEFF's buttons use the primary colour as a background and white as their text colour **this can obviously become and issue if you change the primary colour to a light shade that doesn't work with white text!** But as stated in the [Setting Up & Variables](Setting-up-and-Variables) page its super easy (and encouraged!) to edit and change the styles of the buttons - this is just a base style not meant to be the final style.

```scss
$_button-background-color: $primary-color;
$_button-background-color-hover: shade($primary-color, 25%);

#{$all-buttons}, .button {
  appearance: none;
  background-color: $_button-background-color;
  border: 0;
  border-radius: $base-border-radius;
  color: $white;
  cursor: pointer;
  display: inline-block;
  font-family: $base-font-family;
  font-size: $base-font-size;
  -webkit-font-smoothing: antialiased;
  font-weight: 600;
  line-height: 1;
  padding: $small-spacing $base-spacing;
  text-align: center;
  text-decoration: none;
  transition: background-color $base-duration $base-timing;
  user-select: none;
  vertical-align: middle;
  white-space: nowrap;

  &:hover {
    background-color: $_button-background-color-hover;
    color: $white;
  }

  &:focus {
    outline: none;
    outline-offset: none;
  }

  &:disabled, &.disabled {
    cursor: not-allowed;
    opacity: 0.5;

    &:hover {
      background-color: $_button-background-color;
    }
  }
}
```