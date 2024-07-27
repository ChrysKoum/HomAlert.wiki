### Introduction to EJS (Embedded JavaScript)

EJS (Embedded JavaScript) is a simple templating language that lets you generate HTML markup with plain JavaScript. It is commonly used in Node.js applications to render dynamic web pages.

#### Why Use EJS?

- **Simplicity**: Easy to learn and use, especially if you are familiar with HTML and JavaScript.
- **Integration**: Works seamlessly with Express.js, a popular Node.js framework.
- **Flexibility**: Allows embedding JavaScript code within HTML to create dynamic content.
- **Maintainability**: Helps keep your codebase organized by separating the presentation logic (HTML) from the application logic (JavaScript).

### Getting Started with EJS

#### 1. Setting Up EJS

To use EJS with an Express.js application, you need to install it first:

```sh
npm install ejs
```

#### 2. Configuring EJS in Express.js

After installing EJS, configure your Express.js application to use EJS as the templating engine. Here’s how you can do it:

```javascript
const express = require("express");
const app = express();

// Set the view engine to EJS
app.set("view engine", "ejs");

// Set the directory where your EJS templates are located
app.set("views", "./views");

// Define a route
app.get("/", (req, res) => {
  res.render("index", { title: "Home Page", message: "Welcome to EJS!" });
});

// Start the server
app.listen(3000, () => {
  console.log("Server is running on http://localhost:3000");
});
```

#### 3. Creating EJS Templates

EJS templates are just HTML files with embedded JavaScript. Create a new file called `index.ejs` in the `views` directory:

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title><%= title %></title>
  </head>
  <body>
    <h1><%= message %></h1>
  </body>
</html>
```

In this template, `<%= %>` is used to output the value of a JavaScript expression directly into the HTML. In this case, `title` and `message` are variables passed from the Express.js route handler.

#### 4. Using JavaScript Logic in EJS

You can also include JavaScript logic within your EJS templates. For example, you can use loops and conditionals:

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title><%= title %></title>
  </head>
  <body>
    <h1><%= message %></h1>

    <h2>Items:</h2>
    <ul>
      <% items.forEach(item => { %>
      <li><%= item %></li>
      <% }) %>
    </ul>

    <% if (showFooter) { %>
    <footer>
      <p>Footer content here</p>
    </footer>
    <% } %>
  </body>
</html>
```

In your route handler, you can pass the `items` and `showFooter` variables to the template:

```javascript
app.get("/", (req, res) => {
  const items = ["Item 1", "Item 2", "Item 3"];
  const showFooter = true;
  res.render("index", {
    title: "Home Page",
    message: "Welcome to EJS!",
    items,
    showFooter,
  });
});
```

### Possibilities with EJS

- **Dynamic Content**: Generate dynamic HTML based on data from your server or database.
- **Template Inheritance**: Use partials and includes to reuse common elements like headers, footers, and navigation bars.
- **Form Handling**: Create and handle forms, validating user input and displaying error messages.
- **Loops and Conditionals**: Use JavaScript logic to conditionally render content or iterate over data structures.

### Advanced Usage

#### 1. Including Partials

Partials are reusable pieces of templates that you can include in other templates. For example, you can create a `header.ejs` file:

```html
<header>
  <h1>Site Header</h1>
</header>
```

Then include it in your main template:

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title><%= title %></title>
  </head>
  <body>
    <% include partials/header %>
    <h1><%= message %></h1>
  </body>
</html>
```

#### 2. Layouts

You can create a layout template that includes the structure of your HTML and use it across multiple pages. For example, create a `layout.ejs` file:

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title><%= title %></title>
  </head>
  <body>
    <header>
      <h1>Site Header</h1>
    </header>
    <main><%- body %></main>
    <footer>
      <p>Footer content here</p>
    </footer>
  </body>
</html>
```

Then, in your route handler, you can render the content into the layout:

```javascript
app.get("/", (req, res) => {
  res.render("layout", {
    title: "Home Page",
    body: "<h1>Welcome to EJS!</h1>",
  });
});
```

### Conclusion

EJS is a powerful templating language that allows you to create dynamic and reusable HTML for your web applications. By leveraging its features, you can build maintainable and scalable applications with ease. Whether you're just displaying data from your server or creating complex layouts, EJS provides the flexibility and simplicity needed to get the job done efficiently.
