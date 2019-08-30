This page will go over Docker basics as they relate to the Bisl project

Here is the Dockerfile. Each piece of it will be broken down individually and explained:
```
# Base Image
FROM python:3.6.5-alpine

# Set execution environment
COPY requirements /requirements

# Install dependencies from repository
RUN set -ex \
    && apk add --no-cache --virtual .build-deps \
            gcc \
            make \
            libc-dev \
            musl-dev \
            linux-headers \
            pcre-dev \
            postgresql-dev \
            jpeg-dev \
            zlib-dev \
            libffi-dev \
    && python -m venv --upgrade /bisl \
    && /bisl/bin/pip install -U pip \
    && LIBRARY_PATH=/lib:/usr/lib /bin/sh -c "/bisl/bin/pip install --no-cache-dir -r /requirements/dev.txt" \
    && run_deps="$( \
            scanelf --needed --nobanner --recursive /bisl \
                    | awk '{ gsub(/,/, "\nso:", $2); print "so:" $2 }' \
                    | sort -u \
                    | xargs -r apk info --installed \
                    | sort -u \
    )" \
    && apk add --virtual .python-rundeps $run_deps \
    && apk del .build-deps

RUN apk add --no-cache \
    curl \
    openssh \
    bash \
    git

# Copy your application code to the container (make sure you create a .dockerignore file if any large files or directories should be excluded)
RUN mkdir /code/
WORKDIR /code/
COPY . /code/

ENV IN_DOCKER=True PATH="/usr/sbin:/usr/bin:/sbin:/bin:/bisl/bin"

RUN python manage.py collectstatic --noinput
CMD gunicorn config.wsgi
```

First we have the `FROM` instruction.
```
# Base Image
FROM python:3.6.5-alpine
```
This tells docker what image to pull and base the rest of the Dockerfile instructions on. In this case, we're using an official python docker image that's based on Alpine linux and has Python 3.6.5 installed.

Alpine Linux is a Linux Distro known for being _tiny_. Going from a standard Ubuntu image to Alpine takes your post-build docker image size from about 600mb to only ~100mb. Alpine has its own package manager and structure, so it's good to get familiar with that as it's used often for Docker due to its small size.

The next instruction in the Dockerfile is
```
# Set execution environment
COPY requirements /requirements
```
This does exactly what you would expect. It copies the `requirements` directory located _relative to where the docker command is run_. So you must run the `docker` commands in the same directory that contains the requirements directory. For our project, that is the project root.

The `requirements` directory gets copied to `/` inside the docker image, right at the root of the file system.

The next command is a long one and I'll explain why later in the document
```
# Install dependencies from repository
RUN set -ex \
    && apk add --no-cache --virtual .build-deps \
            gcc \
            make \
            libc-dev \
            musl-dev \
            linux-headers \
            pcre-dev \
            postgresql-dev \
            jpeg-dev \
            zlib-dev \
            libffi-dev \
    && python -m venv --upgrade /bisl \
    && /bisl/bin/pip install -U pip \
    && LIBRARY_PATH=/lib:/usr/lib /bin/sh -c "/bisl/bin/pip install --no-cache-dir -r /requirements/dev.txt" \
    && run_deps="$( \
            scanelf --needed --nobanner --recursive /bisl \
                    | awk '{ gsub(/,/, "\nso:", $2); print "so:" $2 }' \
                    | sort -u \
                    | xargs -r apk info --installed \
                    | sort -u \
    )" \
    && apk add --virtual .python-rundeps $run_deps \
    && apk del .build-deps
```
The docker instruction here is `RUN`. This tells docker to run whatever you tell it _inside the docker container_.

This command is loaded so I'll break it down piece by piece. The first piece is:
```
RUN set -ex \
    && apk add --no-cache --virtual .build-deps \
            gcc \
            make \
            libc-dev \
            musl-dev \
            linux-headers \
            pcre-dev \
            postgresql-dev \
            jpeg-dev \
            zlib-dev \
            libffi-dev \
```

The `set -ex` is a shell command that makes the script stop at any error, and also prints each line with a `+` sign so it's easy to discern what's running in the docker output.

The next and more important part of this is the `apk add` part. `apk` is the Alpine package manager. So we're telling docker to _install some packages.

The flags added to the `apk` command are important though. We're specifically telling `apk` to not cache any packages as they get downloaded and installed. This means we don't have to explicitly clean that cache at the end of our dockerfile, if we want the size to stay small. If we don't add `--no-cache` and don't clean out the cache ourselves, the resulting docker image would be about double the size.

Then the `--virtual .build-deps` flag means that we want all these packages being installed to be linked together _virtually_ and the name of that linked package is going to be `.build-deps`. This allows us to remove all those packages at once using the `apk del .build-deps` found later in the Dockerfile. We don't have to individually remove these packages because `apk` keeps a record of them under the virtual package it created as `.build-deps`.

The build dependencies are only required for building our python packages, so we don't need them to actually run our application and again, remove them to reduce the docker image size.

The next part of that long `RUN` instruction is:
```
&& python -m venv --upgrade /bisl \
    && /bisl/bin/pip install -U pip \
    && LIBRARY_PATH=/lib:/usr/lib /bin/sh -c "/bisl/bin/pip install --no-cache-dir -r /requirements/dev.txt" \
    && run_deps="$( \
            scanelf --needed --nobanner --recursive /bisl \
                    | awk '{ gsub(/,/, "\nso:", $2); print "so:" $2 }' \
                    | sort -u \
                    | xargs -r apk info --installed \
                    | sort -u \
    )" \
    && apk add --virtual .python-rundeps $run_deps \
    && apk del .build-deps
```
First, we're using the system python interpreter (3.6.5 that's baked into the base image from our `FROM` line) and we're creating a virtual environment to isolate our python libraries for our project. We don't especially _need_ a virtualenv since we're already isolated inside the docker container, but by doing this, we can encapsulate our python environment and by using other tools available in the Dockerfile, use that "package" to again, reduce the size of the docker image.

Next we use the new python interpreter inside the virtualenv to install our requirements:
```
&& /bisl/bin/pip install -U pip \
    && LIBRARY_PATH=/lib:/usr/lib /bin/sh -c "/bisl/bin/pip install --no-cache-dir -r /requirements/dev.txt" \
```
We're installing the `/requirements/dev.txt` file specifically, and telling pip to not cache anything while it builds by using the `--no-cache-dir` flag.

This next part is tricky and I'll admit I don't fully understand what the command is actually doing, but I do know that it reduces the docker image size and it's a commonly used snippet throughout Dockerfiles in the community:
```
&& run_deps="$( \
            scanelf --needed --nobanner --recursive /bisl \
                    | awk '{ gsub(/,/, "\nso:", $2); print "so:" $2 }' \
                    | sort -u \
                    | xargs -r apk info --installed \
                    | sort -u \
    )" \
    && apk add --virtual .python-rundeps $run_deps \
```
I'll explain what I know about it. We're using `scanelf` which is a bash command that scans for certain information on executable files. So we're scanning, sorting, and collecting the infromation we want from the python virtualenv, and assigning the results of the sorted scan information to the variable `run_deps`. Then we use `apk add --virtual .python-rundeps $run_deps` to install those executables as an APK virtual package.

The final step of this long `RUN` instruction is to remove the build-deps, as we no longer need them:
```
    && apk del .build-deps
```

This _single command_ actually 20 lines long, and is probably the most confusing part about Dockerfiles so let me explain.

Each docker _instruction_ is cached by docker as a single _thing_ (called a docker layer) that docker has to do. Docker keeps track of those layers and whether or not they have changed since the last time Docker ran a given Dockerfile. If the instruction, or something referenced in the instruction hasn't changed, Docker will reuse the last cached run of that command and doesn't have to rebuild that layer. So, our build step, which takes the longest out of all our steps, is squished into a single line so that it can be cached and it only has to be re-run if something in it changes. Things that would change here include if we change the actual binaries APK needs to install, like adding `git` to the `build_deps`, or adding something to our requirements file for our project.

So by using these layers, docker build times can be reduced to only the time it takes to build the things that have changed since the last run.

Layers are something to keep in mind as you write a Dockerfile because while some things may seem more straightforward to do, like having this huge install line broken up to a more readable set of instructions, that invalidates the layer cache and increases the build time of your docker image.


The next step in the Dockerfile is to install some packages that we actually want to keep:
```
RUN apk add --no-cache \
    curl \
    openssh \
    bash \
    git
```
These will be installed and remain intact and usable in the resulting docker image. For our project, these were used to debug some of the earlier problems when setting up the Docker and heroku workflows. They are unnecessary now and will probably be removed later

Next, we make a directory to house our code on the docker image, then we change into that directory, again inside the docker image, and we copy our code there from our host machine.

```
# Copy your application code to the container (make sure you create a .dockerignore file if any large files or directories should be excluded)
RUN mkdir /code/
WORKDIR /code/
COPY . /code/
```

Some things to note about this. The `WORKDIR` informs docker where to run _all future commands_ found in the Dockerfile. We want to run everything as if we're already _in_ the root of our projects directory, so setting `WORKDIR` to that directory on the docker host does that for us.

Another thing, you'll notice that we copied our requirements dir all by itself at the top of this file, but not we copy it in again along with the rest of our code. The reason for that is, we _want_ the requirements and thus the build layers of the docker image invalidated if we add something to our requirements files. So we have to have the step that copies the requirements dir into the docker image _before_ the step that builds the requirements. However, we _don't_ want to have to build our requirements every time a code change happens or we would be rebuilding the entire docker image every time we made any change to our code, and the docker layer caching wouldn't be used at all. So we copy our code _later_, after the build is complete and requirements are installed.

The next instruction sets Environment variables _inside_ our docker container. These will be available at runtime after the container is built.
```
ENV IN_DOCKER=True PATH="/usr/sbin:/usr/bin:/sbin:/bin:/bisl/bin"
```

Next we have another `RUN` instruction that runs Django's `collectstatic` to make sure any code changes that affect the frontend are placed in the right place to be served
```
RUN python manage.py collectstatic --noinput
```

And finally, we have a single `CMD` instruction. There can _only be one_ `CMD` instruction in a dockerfile. `CMD` tells a docker what to do last when the image is finished and container is starting. In our case, we want to start our web server, `gunicorn`, and use our `config.wsgi` as input for gunicorn. This means that when this docker image is built and the container started, it will be able to take web requests.
```
CMD gunicorn config.wsgi
```

