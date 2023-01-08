# Hello World Example

## Initialize
First we need to initialize our project.

1. `mkdir hello_world`
2. `cd hello_world`
3. `sntl init hello_world python`

Have a look at the templated files. A `src` directory is created for you, which is referenced by the `Dockerfile`. However, we want our lambda to do something, let's implement a simple echo for our hello world example...

4. `echo -en 'def handler(event, context):\n\treturn f"event: {event}"' > src/app.py`

## Build
We can build this project as is, but with no code, our lambda will be empty. Let's add a simple `app.py` with a handler to our directory and go from there.

1. `sntl build`

## Local Deploy
Before going live, it's nice to be able to check if your lambda is working. So lets deploy this lambda locally.

1. `sntl deploy local`
2. `sntl invoke local '{ "hello": "local deployment" }'`

You should see an echo response of your invoke payload.

## Publish
Time to go to the cloud!

1. Ensure you have an ECR repository present in AWS named `hello_world`
2. `sntl login` 
3. `sntl publish`

Your artifact is now published and ready to deploy.

## AWS Deploy

1. `sntl deploy aws`
2. `sntl invoke aws '{ "hello": "aws deployment" }'`