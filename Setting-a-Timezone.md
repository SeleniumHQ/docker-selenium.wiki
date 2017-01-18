By default, our docker containers use the UTC timezone (previously US/Pacific.)  

You are able to specify your own timezone by overriding the `TZ` environment variable.

## Examples

```bash
$ docker run -d selenium/hub -e "TZ=US/Pacific"...
```

```bash
$ docker run -it selenium/node-chrome-debug -e "TZ=US/Eastern"...
```