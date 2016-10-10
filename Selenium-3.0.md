Starting at versions >[3.0.0-beta4](https://github.com/seleniumhq/docker-selenium/tree/3.0.0-beta4) the Node configuration json layout has changed.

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