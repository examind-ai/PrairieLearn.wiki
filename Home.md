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

Use Windows Terminal to remove `node_modules` first (WSL doesn't seem to have the right permission)
```
rm -r -fo node_modules
```

Continue in WSL...

```
npm ci
```

Install pyenv: https://gist.github.com/monkut/35c2ef098b871144b49f3f9979032cee
Note: before installing pyenv, these were the outputs:

Seville (before)
```
$ python --version
Python 2.7.17
$ python3 --version
Python 3.6.7
```

Seville (after)
```
$ python --version
Python 3.9.2
$ python3 --version
Python 3.9.2
```

Manaslu (before)
```
$ python --version
Command 'python' not found...
$ python3 --version
Python 3.8.2
```

Note: the following didn't work, so may need to install pip packages manually:

```
cd graders/python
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
