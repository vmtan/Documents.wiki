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