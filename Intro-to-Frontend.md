## Request-response cycle
1. Client opens a browser, types a URL, presses enter
    * A client is a computer that has access to the web in any way (eg phone, laptop, etc)
1. Browser makes a request to a server
1. Server returns a response to the client
1. Browser renders the response
    * You can view source to see the HTML that the browser is rendering

## Anatomy of a web page
* Content (text, images, videos)
* HTML (structure)
* CSS (layout and design)
* JavaScript (interactivity)

## HTML

### HTML element

```html
<h1 class="title">Hello world</h1>
```

An HTML element consists of
* a start tag (`<h1>`)
* an end tag (`</h1>`)
* some content in between ("Hello world")
* optional attributes (`class="title"`)

### HTML file

```html
<!-- index.html -->

<!doctype html>
<html>
  
  <head>
  </head>
  
  <body>
  </body>

</html>
```

An HTML file has
* A `doctype` which tells the browser which version of HTML you're using
* An `html` element
* A `head` element, which contains meta information for the browser to render the page (eg, CSS files, JavaSript files)
* The `body` element which contains the actual content of the page

### Common HTML elements

What goes in the body?
* `<h1>` - `<h6>`
* `<p>`
* `<img>`
* `<a>`
* `<ul>`
* `<div>`

## CSS

### CSS rule

```css
// main.css

.title {
  font-size: 32px;
}
```

A CSS rule consists of
* a selector (.`title`)
* a property (`font-size`)
* a value (`32px`)

### Common CSS properties
* `color`
* `background-color`
* `font-family`
* `font-size`
* `font-weight`
* `padding-top`, `padding-bottom`
* `margin-top`, `margin-bottom`
* `border-top`, `border-bottom`

Include a CSS file by using a `<link>` element in the `<head>` of your HTML file

```html
<head>
  <link rel="stylesheet" href="main.css">
</head>
```

### Helpful libraries

* [Bootstrap](https://getbootstrap.com/docs/4.2/getting-started/introduction/) for its grid and some of its components (eg cards)
* [Google Fonts](https://fonts.google.com/) for customizing fonts
* [Material Icons](https://material.io/tools/icons/) for icons

## JavaScript

### Brief history
* **JavaScript.**
* **jQuery.** Select and update elements
* **AngularJS.** Organize your code
* **React, Vue.** Auto-update (aka react) based on changes to data

Include a JS file by using a `<script>` element at the bottom of the `<body>` of your HTML file

```html
<body>
  <script src="https://cdn.jsdelivr.net/npm/vue/dist/vue.js"></script>
</body>
```

### Vue

1. Include it
    ```html
    <!-- index.html -->

    <body>
      <div id="app">
        {{ message }}
      </div>

      <script src="https://cdn.jsdelivr.net/npm/vue/dist/vue.js"></script>
    </body>
    ```
1. Use it
    ```javascript
    // main.js

    var app = new Vue({
      el: '#app',
      
      data: {
        message: 'Hello Vue!'
      }
    })  
    ```

    ```html
    <!-- index.html -->

    <body>
      <div id="app">
        {{ message }}
      </div>

      <script src="https://cdn.jsdelivr.net/npm/vue/dist/vue.js"></script>
    </body>
    ```

#### Vue basics
* [Introduction](https://vuejs.org/v2/guide/index.html)
  * Getting Started
  * Declarative Rendering
  * Conditionals and Loops
  * Handling User Input
* [Computed Properties and Watchers](https://vuejs.org/v2/guide/computed.html)
  * Computed Properties
* [List Rendering](https://vuejs.org/v2/guide/list.html)
  * Mapping an Array to Elements with `v-for`
  * `v-for` with an Object
* [Event Handling](https://vuejs.org/v2/guide/events.html)
  * Listening to Events
  * Method Event Handlers
* [Form Input Bindings](https://vuejs.org/v2/guide/forms.html)
  * Basic usage
  * Value Binding
* [Using Axios to Consume APIs](https://vuejs.org/v2/cookbook/using-axios-to-consume-apis.html#ad)

#### Common Vue objects
* `data`
* `computed`
* `methods`
* `mounted`

### Vue charts

Two easy-to-use options might be:
* [vue-google-charts](https://github.com/devstark-com/vue-google-charts)
* [vue-echarts](https://github.com/ecomfe/vue-echarts)

## Outline for co2.gatech.edu

1. [a] **On page load**, make a request to the backend in mounted. [b] **On user update**, make a request to the backend in `methods`
1. Load the response into `data`
1. Use computed properties to prepare data for charts
1. Point the chart at the computed property so that it regenerates when the data changes