### CSS Grid Commands Summary from the Grid Garden Game 

* _grid-column-start_ property: specifies a grid item's start position within the grid columns. 

* When _grid-column-start_ is used alone, the grid item by default will span exactly one column. However, you can extend the item across multiple columns by adding the _grid-column-end_ property.

* When paring _grid-column-start_ and _grid-column-end_, the end value is not always greater than the start value. 

* If you want to count grid lines from the right instead of the left, you can give _grid-column-start_ and _grid-column-end_ negative values. 

* Instead of defining a grid item based on the start and end positions of the grid lines, you can define it based on your desired column width using the _span_ keyword.Keep in mind that _span_ only works with positive values. 

* _grid-column_ is a shorthand property that accept both values of _grid-column-start_ and _grid-column-end_ at once, separated by a slash. For example, _grid-column: 2 / 4_; will set the grid item to start on the 2nd vertical grid line and end on the 4th grid line. 

* _grid-row-start_ works similar to _grid-column-start_.

* _grid-area_ accepts four values separated by slashes: _grid-row-start_, _grid-column-start_, _grid-row-end_, followed by _grid-column-end_. 

* _order_ property specifies the order the grid item. 

* _grid-template-columns_ and _grid-template-rows_ sets up the parent element. For example, _grid-template-columns: 20% 20% 20% 20% 20%_ or _grid-template-columns: repeat(5,20%)_. These properties also take in other units such as pixels and ems. 

* _grid-template_ is a shorthand property that combines _grid-template-rows_ and _grid-template-columns_. For example, _grid-template: 50% 50% / 200px;_ will create a grid with two rows that are 50% each, and one column that is 200 px wide.  
 