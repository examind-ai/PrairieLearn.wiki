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

2021-03-18 update: Didn't install pyenv on Manaslu's WSL

2021-03-18 update: Installed Python 3.8 b/c/ with 3.9, got this error:
```
ERROR: Could not find a version that satisfies the requirement tensorflow==2.4.1
ERROR: No matching distribution found for tensorflow==2.4.1
```
Install 3.8:
```
pyenv install 3.8.8
pyenv global 3.8.8
# Open to terminal to pick up global change
pip install pip --upgrade
pip install pipenv
```

```
cd graders/python
python3 -m pip install -r requirements.txt
```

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
