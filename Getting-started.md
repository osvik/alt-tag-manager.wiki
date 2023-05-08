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


