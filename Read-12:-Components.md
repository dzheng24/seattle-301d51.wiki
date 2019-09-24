 **Partials** are useful tools when there is a need to reuse the same HTML across multiple views. 

Partials are native to EJS. Partials are handy to use when there are repeated elements such as a navigation bar, footer, or anything text that stays "static."

From the demonstration in the article, the author made a _navbar.ejs_ and _footer.ejs_ files under **views/partials** directory. 

To bring in a partial in EJS, the format to use is `<%-include(PARTIAL_FILE)%>`, where the partial file is relative to the template you use it in. 

Below is an example when the author writes in the partial for navbar in the "views/home.ejs" file. 

ex. 
> <%- include('partials/navbar') %>

Partial for footer in the "views/home.ejs" file:

ex. 
> <%- include('partials/footer') %>