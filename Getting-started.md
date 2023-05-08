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

At the end of the container.js file start the container:

```javascript
container.start();
```

## Triggers, tags and the dataLayer object

The alt-tag-manager works similarly to other tag management systems, but not exactly the same.

- **Triggers** watch the page. It can be clicks, form interactions the page load or many other events. Once something they are listening to happens they send a message to the tags.
- **Tags** typically send information to Analytics, tracking or other services when they receive a certain message.
- **The datalayer object** is the format of the message triggers send to tags.
