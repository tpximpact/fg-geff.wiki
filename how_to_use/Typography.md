## Typography

We have already talked about some basic Typography variables like font in the [setup and variables page](Setting-up-and-Variables).

We have some basic helpers for quickly adding style - especially useful for inline spans.

```scss
.bold {
  font-weight: bold;
}

.italic {
  font-style: italic;
}
```

Some easy text aligning classes:

```scss
.center {
  text-align: center;
}

.align_right {
  text-align: right;
}
```

`.dont_break_out` is super useful to force a div to not allow any text to break out of its bounds - think about you are displaying a URL and someone adds a super ridiculously long one that would either spread out of the page, or be hidden off the edge of the div. Where it can it will also try to add in hyphens by default.

```scss
.dont_break_out {
  /* These are technically the same, but use both */
  overflow-wrap: break-word;
  word-wrap: break-word;

  -ms-word-break: break-all;
  /* This is the dangerous one in WebKit, as it breaks things wherever */
  word-break: break-all;
  /* Instead use this non-standard one: */
  word-break: break-word;

  /* Adds a hyphen where the word breaks, if supported (No Blink) */
  -ms-hyphens: auto;
  -moz-hyphens: auto;
  -webkit-hyphens: auto;
  hyphens: auto;
}
```

