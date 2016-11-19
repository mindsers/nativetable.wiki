Add a script tag on your HTML page to import Nativatable class.

```html
<body>
    <div id="tableid"></div>
    <script src="nativetable.min.js"></script>
</body>
```

In your javascript file create a Nativatable element.

```js
let nt= new Nativetable('tableid', {
    sources: data, // list of object to show
    columns: [ // list of columns to show
        "id",
        "name",
        "age"
    ],
    pagination: {
        maxLength: 5 // Paginate data with 5 elements by page
    }
});
```

For more init options, take a look at the [API](api)
