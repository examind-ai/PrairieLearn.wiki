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
Python 3.8.8
$ python3 --version
Python 3.8.8
```

Manaslu (before)
```
$ python --version
Command 'python' not found...
$ python3 --version
Python 3.8.2
```

Can't use Python 3.9 b/c tensorflow 2.4.1 only supports 3.6-3.8: https://pypi.org/project/tensorflow/
With 3.9, I got this error when trying to `python3 -m pip install -r requirements.txt`
```
ERROR: Could not find a version that satisfies the requirement tensorflow==2.4.1
ERROR: No matching distribution found for tensorflow==2.4.1
```

Install Python 3.8.

```
pyenv install 3.8.8
pyenv global 3.8.8
pip install pip --upgrade
pip install pipenv
```

2021-03-18 update: Didn't install pyenv on Manaslu's WSL

```
cd graders/python
python3 -m pip install -r requirements.txt
```

Got this error when running the above:
```
    creating build/temp.linux-x86_64-3.8/pygraphviz
    gcc -pthread -Wno-unused-result -Wsign-compare -DNDEBUG -g -fwrapv -O3 -Wall -fPIC -I/home/johnny/.pyenv/versions/3.8.8/include/python3.8 -c pygraphviz/graphviz_wrap.c -o build/temp.linux-x86_64-3.8/pygraphviz/graphviz_wrap.o
    pygraphviz/graphviz_wrap.c:2711:10: fatal error: graphviz/cgraph.h: No such file or directory
     #include "graphviz/cgraph.h"
              ^~~~~~~~~~~~~~~~~~~
    compilation terminated.
    error: command 'gcc' failed with exit status 1
```

To fix this, executed this (source: https://stackoverflow.com/a/44009261/188740 and reference: https://github.com/pygraphviz/pygraphviz/issues/155):

```
sudo apt-get install python-dev graphviz libgraphviz-dev pkg-config
```

Then proceeded with:

```
python3 -m pip install -r requirements.txt
```

Start postgres:

```
docker run --name pl-postgres -e POSTGRES_USER=postgres -e POSTGRES_HOST_AUTH_METHOD=trust -d -p 5432:5432 postgres
```

Start redis:

```
docker run --name pl-redis -d -p 6379:6379 redis
```
Run tests:

```
npm test
```

2021-03-18: `npm test` stops working on this step and gets stuck:

```
2594) "after all" hook: drop the template database in "{root}":)
```

Run linters:

```
make lint
```

2021-03-18: `make lint` fails with this:

```
eslint --ext js "**/*.js"
/bin/sh: 1: eslint: not found
Makefile:20: recipe for target 'lint-js' failed
make: *** [lint-js] Error 127
```

Run server:

```
node server
```

2021-03-18: `node server` doesn't work with many errors that start with this:

```
error: Unexpected STDERR data: Traceback (most recent call last):
  File "/mnt/c/Users/Johnny/projects/PrairieLearn/lib/python-caller-trampoline.py", line 25, in <module>
    import prairielearn, lxml.html, html, numpy, random, math, chevron, matplotlib
  File "/mnt/c/Users/Johnny/projects/PrairieLearn/question-servers/freeformPythonLib/prairielearn.py", line 1, in <module>
    import lxml.html
ModuleNotFoundError: No module named 'lxml'
 {"childIsNull":false,"callbackIsNull":true,"timeoutIDIsNull":true,"outputStdout":"","outputStderr":"","outputBoth":"","outputData":"","stack":"Error\n    at PythonCaller._errorData (/mnt/c/Users/Johnny/projects/PrairieLearn/lib/code-caller.js:397:29)\n    at PythonCaller._logError (/mnt/c/Users/Johnny/projects/PrairieLearn/lib/code-caller.js:414:30)\n    at PythonCaller._handleStderrData (/mnt/c/Users/Johnny/projects/PrairieLearn/lib/code-caller.js:272:18)\n    at Socket.emit (events.js:311:20)\n    at Socket.EventEmitter.emit (domain.js:482:12)\n    at addChunk (_stream_readable.js:294:12)\n    at readableAddChunk (_stream_readable.js:271:13)\n    at Socket.Readable.push (_stream_readable.js:209:10)\n    at Pipe.onStreamRead (internal/stream_base_commons.js:186:23)","lastCallData":null}
```

Connect to postgres:

```
docker exec -it pl-postgres psql -h localhost -U postgres
\l
\c pltest # after running npm test
\dt
select count(*) from questions;
```
