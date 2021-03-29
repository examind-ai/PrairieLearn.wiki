# Run Tests in Docker Container

```
docker run --rm --name pl-postgres -e POSTGRES_USER=postgres -e POSTGRES_HOST_AUTH_METHOD=trust -d -p 5432:5432 postgres
docker run --rm --name pl-redis -d -p 6379:6379 redis
docker run --rm -w /PrairieLearn -v ${PWD}:/PrairieLearn prairielearn/prairielearn /usr/local/bin/npm ci
docker run --rm -w /PrairieLearn -v ${PWD}:/PrairieLearn prairielearn/prairielearn /usr/local/bin/npm test
```

