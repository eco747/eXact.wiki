The key of eXact are Components and Elements, Hierarchy and events.

- Components are classes (of high level) that manage complex things, respond to events, do the evolved parts and render elements, because in javascript frameworks, the final purpose is to generate javascript / html.
- The elements are the 'things' that will be rendered.

In general, applications are composed of a hierarchy of elements: 
Header bar, left / right Panel, a Menu bar, a Status bar and a place where different parts will be shown depending of the purpose of your application.
Header is composed of your logo, a title, menu bar is composed of sub menus and menu items and so on, this is the hierarchy. Don't be afraid, most of the useful components have already been designed, and yes, of course, you can build your own components.

This hierarchy concept is important, because the most important part of your work (forgetting your business) will be to describe it. In exact, we describe this with JSon. In fact, in javascript, JSon is a simple javascript object.

If i want to describe an application with a header a content and a status bar, i will return this kind of JSon:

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

Each time something change or appear, we have to render or re-render a part of the page (the html). And this is what we will do.

In the rendering method of components, you can integrate a simple or complex logic to decide which parts need to be rendered, with what styles and the desired sizes.  
Components get only one parameter, their configuration. In this configuration object, they will take everything they need to display informations. 

Let's take the button example:
A simple button is a rectangle with a border and a text (yes, it's really a simple button). The logic behind is simple, display the rect, the title and depending of it's state (focus, disabled...) display the correct style.
It will also be a generator of events (clicks). In this case, the button configuration is simple, just a title.
``` javascript
new Button( { title: 'hello beautiful world' } );
```
 
Well, i have to stop and talk about events and hierarchy (it's a rule): **sub elements never know their parents**. They must act as if they were orphans or living in an empty space. So how can they notify somebody that something happen for them ?  - events - The owner of sub items can listen to them for such events or it can give them a callback to call in this case. To do that, it will observe/listen the sub element.

Ok, we can continue with our button. The rendering of our button is simple:

``` javascript
return {
    cls: 'button',
    items: [
        this.title
    ]
}
```

Oups, that all - where is the rect, how do i specify the color and width ? 
By default, all elements are DIV (a rect is html) so our rect is given by the fact that we return an object.  The title is a sub element - direct texts are interpreted by direct texts.  
Concerning size and colors, in exact, the second rule is: **always avoid specifying cosmetic things if you can**. Why ? Because cosmetic is the role of CSS, not hierarchy. The tip here is to say that the DIV's class is 'button' then in css we can define a rule that will describe the cosmetic parts of the button:

``` css
.button {
    border: 1px solid black;
    padding: 4px 8px;
}
```

By the way, you should use a higher level of CSS with something like LESS or SCSS then allow css hierarchy.
Now, we will look at the states ; we talk about focus for example.  
We will add a focus state is our button's class: _focus. So we can now return the following JSon (remember we never change cosmetic) :

``` javascript

var cls = 'button';
if( this._focus ) {
    cls += ' focus';
}

return {
    cls: cls,
    items: [
        this.title
    ]
}
```

We see here that you can specify multiple classes just by separating them with spaces. When our button has the focus, the class attribute will be 'button focus', so in our css, we can reflect this state:

``` css
.button {
    border: 1px solid black;
    padding: 4px 8px;
}
.button.focus {
    background-color: red;  /* i love flashy colors */
}
```

Next operation, update our variable _focus to reflect the focus state of our button. We can do that by specifying in the render function. For now i show you only the return part of this function, the real code should have been:

``` javascript

// Button is a Component
class Button extends Component
{
    // the constructor accept an object as parameter
    constructor( cfg ) {
        super( cfg ); // we pass this objet to our parent class
        this._focus = false; // we initially do now have focus
    }

    // the method called to render our object
    render( ) {

        // our code
        var cls = 'button';
        if( this._focus ) {
            cls += ' focus';
        }

        return {
            cls: cls,
            items: [
                this.title
            ]
        }
    }
}
```

The full code is here now. Let's focus on our render code. We will add 2 event handlers: onfocus and onblur.

``` javascript
        return {
            cls: cls,
            onfocus: this.onFocus,
            onblur: this.onBlur,
            items: [
                this.title
            ]
        }
```



