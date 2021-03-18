## Run the official Docker image:

```
docker run -it --rm -p 4100:3000 prairielearn/prairielearn
```

## Run the official Docker image, but use local PrairieLearn source code (PowerShell):

```
docker run --rm -w /PrairieLearn -v ${PWD}:/PrairieLearn prairielearn/prairielearn /usr/local/bin/npm ci
docker run -it --rm -p 4100:3000 -e NODEMON=true -v ${PWD}:/PrairieLearn prairielearn/prairielearn
```

http://localhost:4100/

## Run natively in WSL

After running `npm ci` with Docker per instructions above...

```
sudo apt-get update
sudo apt-get install python-pip
```

Note: this didn't work, so may need to install pip packages manually:

```
python3 -m pip install -r requirements.txt
```
Result: `/usr/bin/python3: No module named pip`

Start postgres:

```
docker run --name postgres-pl -e POSTGRES_USER=postgres -e POSTGRES_HOST_AUTH_METHOD=trust -d -p 5432:5432 postgres
```

Run tests:
Note: failed due to database.

```
npm test
```

Run linters:

```
make lint
```

Run server:
Note: failed due to redis and python.

```
node server
```
