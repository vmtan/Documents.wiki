## 1. Structure 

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

## 2. Selectors 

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

## 3. Properties
 
Similar to selectors, properties that are too specific will hinder the flexibility of the design. Less is more. Make sure you are not repeating styling or introducing fixed dimensions (when a fluid solution is more acceptable).

* Properties should be followed by a colon and a space.
* All properties and values should be lowercase, except for font names and vendor-specific properties.
* Use hex code for colors, or rgba() if opacity is needed. Avoid RGB format and uppercase, and shorten values when possible: #fff instead of #FFFFFF.
* Use shorthand (except when overriding styles) for background, border, font, list-style, margin, and padding values as much as possible.

### 3.1 Property Ordering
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

### 3.2 Vendor Prefixes

We use grunt-autoprefixer as a pre-commit tool to easily manage necessary browser prefixes, thus making the majority of this section moot. For those interested in following that output without using Grunt, vendor prefixes should go longest (-webkit-) to shortest (unprefixed). All other spacing remains as per the rest of standards.
```css
.sample-output {
    -webkit-box-shadow: inset 0 0 1px 1px #eee;
    -moz-box-shadow: inset 0 0 1px 1px #eee;
    box-shadow: inset 0 0 1px 1px #eee;
}
```

## 4. Values

* Space before the value, after the colon
* Do not pad parentheses with spaces
* Always end in a semicolon
* Use double quotes rather than single quotes, and only when needed, such as when a font name has a space.
* 0 values should not have units unless necessary, such as with transition-duration.
* Line height should also be unit-less, unless necessary to be defined as a specific pixel value. This is more than just a style convention, but is worth mentioning here. More information: http://meyerweb.com/eric/thoughts/2006/02/08/unitless-line-heights/
* Use a leading zero for decimal values, including in rgba().
* Multiple comma-separated values for one property should be separated by either a space or a newline, including within rgba(). Newlines should be used for lengthier multi-part values such as those for shorthand properties like box-shadow and text-shadow. Each subsequent value after the first should then be on a new line, indented to the same level as the selector and then spaced over to left-align with the previous value.

####### Correct
```css
.class { /* Correct usage of quotes */
    background-image: url(images/bg.png);
    font-family: "Helvetica Neue", sans-serif;
}
 
.class { /* Correct usage of zero values */
    font-family: Georgia, serif;
    text-shadow: 0 -1px 0 rgba(0, 0, 0, 0.5),
                       0 1px 0 #fff;
}
```

####### Incorrect
```css
.class { /* Avoid missing space and semicolon */
    background:#fff
}
 
.class { /* Avoid adding a unit on a zero value */
    margin: 0px 0px 20px 0px;
}
```

## 5. Media Queries

Media queries allow us to gracefully degrade the DOM for different screen sizes. If you are adding any, be sure to test above and below the break-point you are targeting.

* It is generally advisable to keep media queries grouped by media at the bottom of the stylesheet.
* Rule sets for media queries should be indented one level in.

####### Example
```css
@media all and (max-width: 699px) and (min-width: 520px) {
 
        /* Your selectors */
}
```

## 6. Commenting

* Comment, and comment liberally. If there are concerns about file size, utilize minified files and the SCRIPT_DEBUG constant. Long comments should manually break the line length at 80 characters.
* Section/subsection headers should have newlines before and after. Inline comments should not have empty newlines separating the comment from the item to which it relates.

####### For sections and subsections:
```css
/**
* #.# Section title
*
* Description of section, whether or not it has media queries, etc.
*/
 
.selector {
    float: left;
}
```

####### For inline:
```css
/* This is a comment about this selector */
 
.another-selector {
    position: absolute;
    top: 0 !important; /* I should explain why this is so !important */
}
```