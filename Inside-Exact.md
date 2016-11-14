The key of eXact are Components and Elements.

- Components are classes (of high level) that manage complex things, respond to events, do the evolved parts and render elements, because in javascript frameworks, the final purpose is to generate javascript / html.
- The elements are the 'things' that will be rendered.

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

An application is not static (if it is, just write it in html), so a lot of elements may change in response of user actions: menu selection, open a window...

Each time something change or appear, we have to render or re-render a part of the page (the html). And that we will do.

In the rendering method of components, you can integrate a simple or complex logic to decide which parts need to be rendered, with what styles and the desired sizes.  
Components get only one parameter, their configuration. In this object, they will take everything they need to display informations. 

Let's take the button example:
A simple button has a border and a text (yes, it's really a simple button). The logic behind is simple, depending of it's state, we will render something different - it's title, focus, disabled...
The button configuration is simple, just a title.
And finally, it will be a generator of events (clicks).

Well, i have to stop and talk about events and hierarchy: Sub elements never (it's a rule) know their parents. They must act as if they were orphans or living in an empty space. So how can they notify somebody that something happen for them ?  
Events. 
The owner of sub items can listen to them for such events or it can give them a callback to call in this case.
























