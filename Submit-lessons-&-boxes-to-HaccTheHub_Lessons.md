Besides from the included 1 lessons with 4 boxes, users can also import community built lessons along with their required boxes.

**Note: anything inside <> is a placeholder**

A submission contains the followings:
* 1 `<lesson_name>.yml` file with:
   * Details on the lesson
   * 1 or more boxes which the lesson requires (optional)
* 1 `<lesson_name>.md` file with written instructions on how to complete the lesson
* 1 `<box_name>.yml` file for building & publishing the box(es) which the lesson requires in Github Actions

 ## `lessons/<lesson_name>/<lesson_name>.yml`
This file will be used when adding this particular lesson to a user's self hosted HaccTheHub instance.
```yml
lessons:
    - name: "<lesson_name>"
      displayname: "Lesson Full Name"
      description: "The description duh"
      objective: "What the lesson aims to acomplish"
      prerequisites: "Do you need them to be familar with the tool or something?"
      boxes:
          - "vlos"
          - "<box_name>"

boxes:
    - name: "<box_name>"
      displayname: "Full Box Name"
      image: "cu64/<box_name>"
      tag: "latest"
      ports:
          - host: 8080
            src: 80
            prot: "tcp"
```

The `ports` under `boxes` is optional and is used to forward a port inside the docker to the host.

## `lessons/<lesson_name>/<lesson_name>.md`
```md
## Lesson Name

Short description

### Step 1

Open up your terminal

### Step 2

Do something
```

## Box

Place the `Dockerfile` and related scripts inside `boxes/<box_name>`

For example the following scripts are used to build the `nmap_target` box

```Dockerfile
FROM alpine

RUN apk add --update --no-cache openssh

ENTRYPOINT [ "/entrypoint.sh" ]
COPY entrypoint.sh /
```

```bash
#!/bin/sh
ssh-keygen -A
exec /usr/sbin/sshd -D -e "$@"
```

## `.github/workflows/<box_name>.yml`
```yml
name: Build <box_name> image

on:
  push:
    branches: [ main ]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
    - name: Check Out Repo
      uses: actions/checkout@v2

    - name: Login to Docker Hub
      uses: docker/login-action@v1
      with:
        username: ${{ secrets.DOCKER_HUB_USERNAME }}
        password: ${{ secrets.DOCKER_HUB_ACCESS_TOKEN }}

    - name: Set up Docker Buildx
      id: buildx
      uses: docker/setup-buildx-action@v1

    - name: Cache Docker layers
      uses: actions/cache@v2
      with:
        path: /tmp/.buildx-cache
        key: ${{ runner.os }}-buildx-${{ github.sha }}
        restore-keys: |
          ${{ runner.os }}-buildx-
    - name: Build and push
      id: docker_build
      uses: docker/build-push-action@v2
      with:
        context: ./boxes/<box_name>
        file: ./boxes/<box_name>/Dockerfile
        builder: ${{ steps.buildx.outputs.name }}
        push: true
        tags:  ${{ secrets.DOCKER_HUB_USERNAME }}/<box_name>:latest
        cache-from: type=local,src=/tmp/.buildx-cache
        cache-to: type=local,dest=/tmp/.buildx-cache
    - name: Image digest
      run: echo ${{ steps.docker_build.outputs.digest }}
```