Run the official Docker image:

```
docker run -it --rm -p 4100:3000 prairielearn/prairielearn
```

Run the official Docker image, but use local PrairieLearn source code (PowerShell):

```
docker run -w /PrairieLearn --name pl-local-source -v ${PWD}:/PrairieLearn prairielearn/prairielearn /usr/local/bin/npm ci
docker run --name pl-local-source -it -p 4100:3000 -e NODEMON=true -v ${PWD}:/PrairieLearn prairielearn/prairielearn
```

http://localhost:4100/