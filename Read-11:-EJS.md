**EJS**, or Embedded JavaScript templating, is a simple templating language that lets you generate HTML markup with plain JavaScript. 

In the tutorial, the author configured his application to use EJS inside his _server.js_ file. The author needs an "index page", which is full width; and an "about page", which is the sidebar. 

The author sets EJS as the "view engine" for the Express application using this line of code:
`app.set('view engine', 'ejs');` 

Next, the author uses "res.render" to load up an ejs view file. Example for the index page below:

> app.get('/', function(req, res){

>     res.render('pages/index');

> });

Example for the about page below:
> app.get('/about', function(req, res){

>     res.render('pages/about');

> });

**Partials**: a lot of code that is reused. The author made three files called "head.ejs", "header.ejs", and "footer.ejs". 

After the partials are defined, the author calls them in the files that he needs. The syntax to use an EJS partial is `<% include FILENAME %>`. THe path to the partial is **relative** to the current file. 

For example, in the "index.ejs" file, the author writes:

> `<head>`

>    `<% include ../partials/head %>`

> `</head>`

EJS also has the ability to easily pass variables to our views. In the "app.get('/') route" in "server.js" file, the author created a tagline by using a variable:
`var tagline = 'some words';`

To call that variable, the author can use `<% = tagline %>` in his index.ejs file. For example:
`<p><% = tagline %><p>`




