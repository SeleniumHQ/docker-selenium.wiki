# Getting Started with Hub / Nodes

> To start, we need to pull the necessary images.  In these examples, we will be using Chrome and Firefox browsers.

## Step 1

`$ docker pull selenium/hub selenium/node-chrome selenium/node-firefox`

> This will pull from hub.docker.com, the three official images. **Note**: when you omit a version at the end, it will default to "latest" tag.  To specify a version, simply add `:<version>` at the end.  E.g: `selenium/hub:3.3.1`

## Step 2

Now that we have the images pulled down, let's run them.

### Running the Hub
```bash
$ docker run -p 4444:4444 --name selenium-hub selenium/hub
# Run the hub, forwarding the "4444" port from the docker container to the host machine.
```

### Running the Chrome node
```bash
$ docker run --link selenium-hub:hub selenium/node-chrome
# Run the chrome node and link it to the `--name` we specified for the hub.
```

### Running the Firefox node
```bash
$ docker run --link selenium-hub:hub selenium/node-chrome
# Run the firefox node and link it to the `--name` we specified for the hub.
```