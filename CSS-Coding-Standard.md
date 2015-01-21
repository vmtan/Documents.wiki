## Structure 

* Use spaces, not tabs, to indent each property.
* Add two blank lines between sections and one blank line between blocks in a section.
* Each selector should be on its own line, ending in either a comma or an opening curly brace. Property-value pairs should be on their own line, with one tab of indentation and an ending semicolon. The closing brace should be flush left, using the same level of indentation as the opening selector.

####### Correct
```css
#selector-1,
#selector-2,
#selector-3 {
    background: #fff;
    color: #000;
}
```
####### Incorrect
```css
#selector-1, #selector-2, #selector-3 {
    background: #fff;
    color: #000;
    }
 
#selector-1 { background: #fff; color: #000; }
```

## Selectors 

* Use lowercase and separate words with hyphens when naming selectors. Avoid camelcase and underscores.
* Use human readable selectors that describe what element(s) they style
* Attribute selectors should use double quotes around values
* Refrain from using over-qualified selectors, div.container can simply be stated as .container

####### Correct
```css
#comment-form {
    margin: 1em 0;
}
 
input[type="text"] {
    line-height: 1.1;
}
```
####### Incorrect
```css
#commentForm { /* Avoid camelcase. */
    margin: 0;
}
 
#comment_form { /* Avoid underscores. */
    margin: 0;
}
 
div#comment_form { /* Avoid over-qualification. */
    margin: 0;
}
 
#c1-xr { /* What is a c1-xr?! Use a better name. */
    margin: 0;
}
 
input[type=text] { /* Should be [type="text"] */
    line-height: 110% /* Also doubly incorrect */
}
```

## Properties
 
Similar to selectors, properties that are too specific will hinder the flexibility of the design. Less is more. Make sure you are not repeating styling or introducing fixed dimensions (when a fluid solution is more acceptable).

* Properties should be followed by a colon and a space.
* All properties and values should be lowercase, except for font names and vendor-specific properties.
* Use hex code for colors, or rgba() if opacity is needed. Avoid RGB format and uppercase, and shorten values when possible: #fff instead of #FFFFFF.
* Use shorthand (except when overriding styles) for background, border, font, list-style, margin, and padding values as much as possible.

### Property Ordering
“Group like properties together, especially if you have a lot of them.”
* Display
* Positioning
* Box model
* Colors and Typography
* Other

####### Example:
```css
#overlay {
    position: absolute;
    z-index: 1;
    padding: 10px;
    background: #fff;
    color: #777;
}
```

### Vendor Prefixes

We use grunt-autoprefixer as a pre-commit tool to easily manage necessary browser prefixes, thus making the majority of this section moot. For those interested in following that output without using Grunt, vendor prefixes should go longest (-webkit-) to shortest (unprefixed). All other spacing remains as per the rest of standards.
```css
.sample-output {
    -webkit-box-shadow: inset 0 0 1px 1px #eee;
    -moz-box-shadow: inset 0 0 1px 1px #eee;
    box-shadow: inset 0 0 1px 1px #eee;
}
```