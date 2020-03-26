In order to prevent pushing up to existing tags and breaking existing functionality, a tagging convention has been created for the Docker repositories.  The formula is as such:

#### Selenium 4.x and above

```
<Major>.<Minor>.<Patch>-<YearMonthDay>
```
Notes:
- The `<Major>.<Minor>.<Patch>` bit matches the Selenium versions that will be downloaded.
- Changelogs can be seen at the [Releases Page](https://github.com/seleniumhq/docker-selenium/releases)


#### Selenium 2.x and 3.x

```
<Major>.<Minor>.<Patch>-<Chemical Element in Alphabetical order>
```

Notes:

- The `<Major>.<Minor>.<Patch>` bit matches the Selenium versions that will be downloaded.
- The chemical elements come from [https://sciencenotes.org/list-of-chemical-elements-in-alphabetical-order/](https://sciencenotes.org/list-of-chemical-elements-in-alphabetical-order/).  
- Changelogs can be seen at the [Releases Page](https://github.com/seleniumhq/docker-selenium/releases)
