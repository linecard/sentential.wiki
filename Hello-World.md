### prerequisites
you have initialized the [explore project](https://github.com/wheegee/sentential/wiki/Initialize-Project) and are operating in said directory.

### Code
Lambdas aren't of much use if they don't have any code to run, so let's start with a simple `echo` style function to return the lambda invoke event.

Create a file `src/app.py` and populate it with...
```python
def handler(event, context):
     return f"echo: {event}"
```

### Build
`sntl build`

### Publish
`sntl login && sntl publish`

### Deploy
`sntl deploy aws`

### Invoke
`sntl invoke aws '{ "hello": "world!" }'`

You should see in your output...
```
'"echo: {\'hello\': \'world!\'}"'
```