In your html pages, in the head section, link to the tagmanager and the container scripts:

```html
<script src="tagmanager.js" defer></script>
<script src="container.js" defer></script>
```

Your tags, triggers and other configurations are done in your `container.js` file.

Enable logging in the developer console to debug:

```javascript
tagManager.debug = true;
```

Create a container:

```javascript
const container = Object.create(tagManager);
```

At the end of the `container.js` file start the container:

```javascript
container.start();
```

## Triggers, tags and the dataLayer object

The alt-tag-manager works similarly to other tag management systems, but not exactly the same.

- **Triggers** watch the page. It can be clicks, form interactions the page load or many other events. Once something they are listening to happens they send a message to the tags.
- **Tags** typically send information to Analytics, tracking or other services when they receive a certain message.
- **The datalayer object** is the format of the message triggers send to tags.

## Create a simple trigger

Let's create a simple trigger in `container.js` that will allow us to track clicks in the web's photo carousel:

```javascript
container.trigger("click", ".carousel", {
    "event": "click",
    "element": "photo carousel"
});
```

To test the trigger go to the page, click in the carousel and then open the developer console. Then type:

```javascript
dataLayer
```

In the dataLayer array one of the last elements should be:

```javascript
{
    "event": "click",
    "element": "photo carousel"
}
```

You have just created your first trigger, but a trigger won't do anything without one or more tags that act on it.

But first let's explain `container.trigger`:
- The 1st parameter is the [DOM event](https://developer.mozilla.org/en-US/docs/Web/Events#event_listing), in this example `click`
- The 2nd parameter is the CSS selector. In the example above it's an element with the `carousel` class. If this parameter is empty ("") it will listen to the window object.
- The 3rd parameter is an object with one or as many key value pairs as you want. Often one key `event` but it's not required.

## Create a simple tag

Let's create a simple example tag example for the trigger above:

```javascript
container.tag(function(params) {
    if (
        params.event === "click" && params.element === "photo carousel"
    ) {
        alert("You have clicked in the photo carousel in the page: " + container.variables.title);
    }
});
```

A tag usually has 2 sections:
1. A condition when the tag executes that may include conditions based on key/values in the dataLayer or anything accessible trough JavaScript 
2. The code to execute that may include values of the dataLayer, variables or anything accessible trough JavaScript.
