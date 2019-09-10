          **jQuery** is a JavaScript file that you include in your web pages. It lets you find elements using CSS-style selectors and then do something with the elements using jQuery methods. jQuery makes coding easier, because they
            * are much faster at selecting elements
            * can be a lot more accurate about which elements to select
            * often require a lot less code than older DOM methods 
            * are already used by most front-end developers
           An example of using jQuery methods:
              $('li.hot').addClass('complete');
            In the above example, $('li.hot') refers to a jQuery selection; the ".", or the member operator, indicates that the method on the right should be used to update the elements in the jQuery object on the left; "addClass('complete')" is the method of the jQuery object used to update the elements it contains. 

          When you select one or more elements, a jQuery object is returned. It is also known as a matched set or a jQuery selection. _ex._ $('ul')
          Some jQuery methods both retrieve information from, and update the contents of, elements. But they do not always apply to all elements. 
          ### Getting Element Content
          The .html() method, retrieves only the HTML inside the first element in the matched set, along with any of its descendants. 
          The .text() method, returns the content from every element in the jQuery selection, along with the text from any descendants. 
          ### Updating elements 
          .html() - this method gives every element in the matched set the same new content. The new content may include HTML.
          .text() - this method gives every element in the matched set the same new text content. Any markup would be shown as text.
          .replaceWith() - this method replaces every element in a matched set with new content. It also returns the replaced elements. 
          .remove() - this method removes all of the elements in the matched set. 
          ### Inserting elements
          .before() - this method inserts content before the selected elements.
          .after() - this method inserts content after the selected elements.
          .prepend() - this method inserts content inside the selected elements, after the opening tag.
          .append() - this method inserts content inside the selected elements, before the closing tag. 

