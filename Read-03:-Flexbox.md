# Flexbox commands notes from the Froggy game

_justify-content_ property: aligns items horizontally; takes in following values:
* flex-start: align items to the left side of the container
* flex-end: align items to the right side of the container
* center: align items at the center of the container
* space-between: items display with equal spacing between them
* space-around: items display with equal spacing around them 

_align-items_ property: aligns items vertically; takes in following values:
* flex-start: align items to the top of container
* flex-end: align items to the bottom of container
* center: align items to the center of container
* baseline: items display at the baseline of container 
* stretch: items are stretched to fit the container 

_flex-direction_ property: defines the direction items are placed in the container; takes in following values:
* row: items are placed the same as the text direction
* row-reverse: items are placed opposite to the text direction
* column: items are placed top to bottom 
* column-reverse: items are placed bottom to top 

**When you set the direction to a reversed row or column, start and end are also reversed.**
**When the flex direction is a column, justify-content changes to vertical, and align-items changes to horizontal.**

_align-self_ property: accepts the same values as _align-items_ and its value for the specific item. 
_flex-wrap_ property: specifies items that are forced onto a single line, or can be wrapped on multiple lines. Takes in following values:
* nowrap: every item is fit to a single line
* wrap: items wrap around to additional lines 
* wrap-reverse: items wrap to additional lines in reverse 

_flex-flow_ property: combines the flex-direction and flex-wrap properties. Takes in the value of one of each properties, separated by a space. For example: flex-flow: row wrap;
_align-content_ property: sets how multiple lines are spaced apart from each other. 



