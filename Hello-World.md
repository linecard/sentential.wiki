# Build Publish Deploy

### Preflight
Make sure you have an ECR repository created named `hello_world` and that you have rights to it.

### Initialize
1. `mkdir hello_world`
2. `cd hello_world`
3. `sntl init hello_world python`

### Add your code
create `src/app.py` with the contents...
```python
def handler(event, context):
     return f"event was: {event}"
```

### Build
5. `sntl build`

### Publish
6. `sntl login && sntl publish` 

### Deploy
7. `sntl deploy aws`

### Say Hello!
7. `sntl invoke aws '{ "hello": "world!" }'`