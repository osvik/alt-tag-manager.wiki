Variables are easy to use ways to access data about the page, the user's browser or the current date+time.

They can be used in tags, both on the condition or procedure section. They can also be used in triggers.

## Full list of current variables

### Page

#### Path

```javascript
container.variables.path
```

#### Title

```javascript
container.variables.title
```

#### Referrer

```javascript
container.variables.referrer 
```

#### Origin

```javascript
container.variables.origin
```

#### Hash

```javascript
container.variables.hash
```

#### Param

For example:

```javascript
container.variables.param("utm_source")
```

#### Form values

For example:

```javascript
container.variables.form("#myform") 

container.variables.form("#myform").email 
```

### Current date + time (in the user's timezone)

#### Date

```javascript
container.variables.now.date
```

#### Year

```javascript
container.variables.now.year
```

#### Month

```javascript
container.variables.now.month
```

#### Day

```javascript
container.variables.now.day
```

#### Week day

```javascript
container.variables.now.weekday
```
(1 is Sunday, 7 is Saturday)

#### Hour

```javascript
container.variables.now.hour
```

#### Minute

```javascript
container.variables.now.minute
```

#### Timezone

```javascript
container.variables.now.timezone
```

#### Timezone offset

```javascript
container.variables.now.timezoneOffset
```

### Cookie

Please note that set and delete may not work for certain cookies, depending on path and domain. Always test. 

#### Set

```javascript
container.variables.setCookie("foo", "bar", 5); 
```

#### Get

```javascript
container.variables.getCookie("foo"); 
```

#### Delete

```javascript
container.variables.deleteCookie("foo");
```
