Get Started using Selenium 3.0!
===============================

The Selenium 3.0 images are now available on Docker Hub, and are ready to be used!

### *Using bare commands...*

```bash
$ docker pull selenium/hub:3.0.0-actinium
#=> pull down 3.0 hub image
$ docker pull selenium/node-chrome:3.0.0-actinium
#=> pull down 3.0 node-chrome image. (firefox is, of course also available)

$ docker run -d --name selenium-hub -p 4444:4444 selenium/hub:3.0.0-actinium
#=> start up the hub and expose 4444
$ docker run -d --link selenium-hub:hub selenium/node-chrome:3.0.0-actinium
#=> start up a chrome node that connects to the running hub
```

### *Using docker-compose.yml*

```yaml
---
hub:
  image: selenium/hub:3.0.0-actinium
  ports:
    - 4444:4444

chrome:
  image: selenium/node-chrome:3.0.0-actinium
  links:
    - hub
```

*then run*

```bash
$ docker-compose up -d
#=> boot up a hub and a single chrome instances in detached mode
$ docker-compose scale chrome=10
$=> start up 9 more chrome nodes so there are 10 in total
```

Node Configuration
==================

Starting at versions >[3.0.0-beta4](https://github.com/seleniumhq/docker-selenium/tree/3.0.0-actinium) the Node configuration json layout has changed.

Previously, the `nodeConfig.json` file had this format:

```json
{
  "capabilities": [
    ...
  ],
  "configuration": {
    ...
  }
}
```

Now, the configuration looks like this:

```json
{
  "capabilities": [

  ],
  ...
}
```

The change, is that whatever was previously under the "configuration" object, is now just part of the root object.