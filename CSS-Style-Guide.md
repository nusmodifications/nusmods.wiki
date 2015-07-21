The following CSS style guide is modified from [ThinkUp's CSS Style Guide](https://github.com/ThinkUpLLC/ThinkUp/wiki/Code-Style-Guide:-CSS) and [@mdo](https://github.com/mdo)'s [CSS style guide](http://codeguide.co/).

## Indentation

Use an indent of two spaces, with no tabs.

## Names & Capitalization

Typically, id and class names should be in lower case and delimited by hyphens. The exception will be when class names contain enumerated values. HTML elements should be in lower case.

```
#page-container { ... }
.class-name { ... }
body { ... }

/* Exceptions */
.label-COMPLETED { ... }
.label-DROPPING_OFF { ... }
```

## Selectors

Selectors should be on a single line, with a space after the last selector, followed by an opening brace. A selector block should end with a closing curly brace that is unindented and on a separate line. A blank line should be placed between each selector block. Selectors should never be indented.

```
selector-1 {
}

selector-2 {
}
```

Multiple selectors should each be on a single line, with no space after each comma. This is to facilitate diffing.

```
selector1,
selector2,
selector3,
selector4 {
}
```

## Property-Value Pairs

Property-value pairs should be listed starting on the line after the opening curly brace. Each pair should:

- Be on its own line.
- Be indented one level.
- Have a single space after the colon that separates the property name from the property value;
- End with a semicolon.
- Comma-separated property values should include a space after each comma (e.g., box-shadow).
- Don't include spaces after commas within `rgb()`, `rgba()`, `hsl()`, `hsla()`, or `rect()` values. This helps differentiate multiple color values (comma, no space) from multiple property values (comma with space).
- Don't prefix property values or color parameters with a leading zero (e.g., `.5` instead of `0.5` and `-.5px` instead of `-0.5px`).
- Quote attribute values in selectors, e.g., `input[type="text"]`. They’re only optional in some cases, and it’s a good practice for consistency.
- Avoid specifying units for zero values, e.g., `margin: 0;` instead of `margin: 0px;`.

```
/* Bad */
.selector, .selector-secondary, .selector[type=text] {
  background-color:rgba(0, 0, 0, 0.5);
  box-shadow:0px 1px 2px #ccc,inset 0 1px 0 #fff;
  margin:0px;
  padding:15px
}

/* Good */
.selector,
.selector-secondary,
.selector[type="text"] {
  background-color: rgba(0,0,0,.5);
  box-shadow: 0 1px 2px #ccc, inset 0 1px 0 #fff;
  margin: 0;
  padding: 15px;
}
```

If you prefer in alphabetical order by property. This is to facilitate visual binary scanning of the properties when locating a particular property.

```
/* Bad */
body {
  width: 500px;
  font-weight: normal;
  background: #000;
}

/* Good */
body {
  background: #000;
  font-weight: normal;
  width: 500px;
}
```

For properties with multiple values, separate each value with a single space following the comma(s).

```
  font-family: Helvetica, sans-serif;
```

If a single value contains any spaces, that value must be enclosed within single quotation marks.

```
/* Bad */
font-family: "Lucida Grande", Helvetica, sans-serif;

/* Good */
font-family: 'Lucida Grande', Helvetica, sans-serif;
```

## Shorthand Notation

Strive to limit use of shorthand declarations to instances where you must explicitly set all the available values. Common overused shorthand properties include:

- `padding`
- `margin`
- `font`
- `background`
- `border`
- `border-radius`

Often times we don't need to set all the values a shorthand property represents. For example, HTML headings only set top and bottom margin, so when necessary, only override those two values. Excessive use of shorthand properties often leads to sloppier code with unnecessary overrides and unintended side effects.

```
/* Bad */
.element {
  background: red;
  background: url("image.jpg");
  border-radius: 3px 3px 0 0;
  margin: 0 0 10px;
}

/* Good */
.element {
  background-color: red;
  background-image: url("image.jpg");
  border-top-left-radius: 3px;
  border-top-right-radius: 3px;
  margin-bottom: 10px;
}
```

## Colors

When denoting color using hexadecimal notation, use lower case letters so that it is easier to distinguish between the characters. Both three-digit and six-digit hexadecimal notation are acceptable; but if it’s possible to specify the desired color using three-digit hexadecimal notation, do so as you’ll save the end-user a few bytes of download time.

```
.selector {
  color: #FFF;    /* Bad */
  color: #FE98AB; /* Bad */
  color: #fff;    /* Good */
  color: #fe98ab; /* Good */
}
```

## Nesting

When nesting selectors and the parent selector has its own properties, put property values before the child selectors, and leave a line between them:

```
/* Bad */
.parent {
  color: #fff;
  margin: 10px;
  .child {
    color: #000;
  }
  .child-2 {
    color: #111;
  }
}

/* Good */
.parent {
  color: #fff;
  margin: 10px;

  .child {
    color: #000;
  }

  .child-2 {
    color: #111;
  }
}
```

## Variable Naming

Following the naming convention of `id` and `class`, use hyphen delimiters for variables:

```
/* Bad */
$brandPrimary: #f60;
$brand_primary: #f60;

/* Good */
$brand-primary: #f60;
```

## References

- [https://github.com/ThinkUpLLC/ThinkUp/wiki/Code-Style-Guide:-CSS](https://github.com/ThinkUpLLC/ThinkUp/wiki/Code-Style-Guide:-CSS)
- [http://codeguide.co/](http://codeguide.co/)