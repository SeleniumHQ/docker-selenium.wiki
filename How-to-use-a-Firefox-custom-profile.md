**Note**: At the moment of the last edit of this guide, there is [an issue in GeckoDriver](https://github.com/mozilla/geckodriver/issues/1058) that does not allow us to use a profile in a given folder. The issue mentions a [workaround](https://github.com/mozilla/geckodriver/issues/1058#issuecomment-347952270) to bypass the problem, which you can use to build your own image and continue using this guide. The alternative for this is to send a Base64-encoded ZIP of a profile directory through the capabilities.

## Why
This is useful when a profile is used often, but instead of sending it through the capabilities in every single test, it could be copied once to the node and used multiple times by every test, reducing the amount of data sent through the network.

## Steps to follow in the host machine.

### Create a Firefox Profile
* You can follow the instructions provided at: https://support.mozilla.org/en-US/kb/profile-manager-create-and-remove-firefox-profiles
* Give the profile a name we can refer in the next steps. E.g. `selenium`
* Create the profile in the default location (keep in mind the location for the next steps).

### Copy the created profile to a given folder
* In OSX, the profiles are located at `~/Library/Application Support/Firefox/Profiles`. Find where they are in your operating system.
* In the profiles folder you will find the profile you just created, for this case we will use the folder name `hcqx24zh.selenium`.
* Copy the profile to a folder called `firefox` in a given location. E.g.:
 ```
 mkdir /tmp/firefox_profiles/
 cp -r ~/Library/Application Support/Firefox/Profiles/hcqx24zh.selenium /tmp/firefox_profiles/
 ```

## Start the docker-selenium container

We will mount the folder where we placed the profile to the container. Here are examples with `docker-compose` and  a normal `docker run...` command: 

 ```
 docker run --rm -p 4444:4444 -p 5900:5900 \
   -v /tmp/firefox_profiles:/tmp/firefox_profiles \
   -e JAVA_OPTS selenium/standalone-firefox-debug:latest
 ```

or

```
# To execute this docker-compose yml file use `docker-compose -f <file_name> up`
# Add the `-d` flag at the end for detached execution
version: '2'
services:
  firefox:
    image: selenium/node-firefox-debug:latest
    volumes:
      - /dev/shm:/dev/shm
      - /tmp/firefox:/tmp/firefox_profiles
    ports:
      - "5900:5900"
    depends_on:
      - hub
    environment:
      HUB_HOST: hub

  hub:
    image: selenium/hub:latest
    ports:
      - "4444:4444"
```

### Using the profile when running the test

The profile path needs to be passed through `FirefoxOptions`, keep in mind that this is the path _inside_ the container. Example code:

```
FirefoxOptions firefoxOptions = new FirefoxOptions();
firefoxOptions.addArguments("-profile", "/tmp/firefox_profiles/hcqx24zh.selenium");

WebDriver driver = new RemoteWebDriver(new URL("http://localhost:4444/wd/hub"), firefoxOptions);
```

## Keep in mind
* Seems that the profile stores paths relative to the machine/OS. In this example, the custom profile was created in OSX and it was being used in the docker-selenium container (Ubuntu), and some of the configured options were not present due to this. So better double check that the options are there or just create the profile in an Ubuntu machine.



  