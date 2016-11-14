The key of eXact are Components, Templates and Elements.

- Components are classes (of high level) that manage complex things, respond to events, do the evolved parts and render elements, because in javascript frameworks, the final purpose is to generate javascript / html.

- Templates are classes or functions that accelerate the writing of things.

- And finally the elements that will be rendered - the 'things' named previously.

In general, applications are composed of a hierarchy of elements: 
Header bar, left / right Panel, a Menu bar, a Status bar and a place where different parts will be shown depending of the purpose of your application.
Header is composed of your logo, a title, menu bar is composed of sub menus and menu items and so on, this is the hierarchy. Don't be afraid, most of the useful components have already been designed, and yes, of course, you can build your own components.

This hierarchy concept is important, because the most important part of your work (forgetting your business) will be to describe it. In exact, we describe this with JSon. In fact, in javascript, JSon is a simple javascript object.

If i want to describe an application with a header a content and a status bar, you will return this kind of JSon:

``` javascript
return {
    items: [
        header,
        content,
        statusbar
    ]
}
```

The main window is the root object and hierarchy is given by it's 'items'. There is no limit in depth in the hierarchy, you can describe all your app this way (nobody do that but you should).

``` javascript
return {
    items: [
        {
            items: [
                {
                     items: [
                       ... and so on ...
                     ]
                }
            ]
        },
        {
            items: [
                {
                     items: [
                       ... and so on ...
                     ]
                }
            ]
        },
        ...
    ]
}
```













