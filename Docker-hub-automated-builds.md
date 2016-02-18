docker hub produces 11 builds chained together starting with base.

* https://hub.docker.com/r/selenium/standalone-firefox-debug/~/settings/automated-builds/
* https://hub.docker.com/r/selenium/standalone-firefox/~/settings/automated-builds/
* https://hub.docker.com/r/selenium/node-firefox-debug/~/settings/automated-builds/
* https://hub.docker.com/r/selenium/node-firefox/~/settings/automated-builds/

* https://hub.docker.com/r/selenium/standalone-chrome-debug/~/settings/automated-builds/
* https://hub.docker.com/r/selenium/standalone-chrome/~/settings/automated-builds/
* https://hub.docker.com/r/selenium/node-chrome-debug/~/settings/automated-builds/
* https://hub.docker.com/r/selenium/node-chrome/~/settings/automated-builds/

* https://hub.docker.com/r/selenium/node-base/~/settings/automated-builds/

* https://hub.docker.com/r/selenium/hub/~/settings/automated-builds/
* https://hub.docker.com/r/selenium/base/~/settings/automated-builds/


Docker latest tag is build from the master branch

for other tag I setup a branch named based on version number for example 2.49.1 (as long as master is advancing the branch label should advance with it). When new version of selenium I create a new branch off master (example: 2.50.0) and abandon branch 2.49.1 (if I don't want to have it built we can delete it from hub.docker builds).

