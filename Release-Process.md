A docker-selenium release follows an upstream [Selenium](https://github.com/SeleniumHQ/selenium/releases) release. Every step runs in GitHub Actions. The commits and pull requests are made by "Selenium CI Bot".

Release tags look like `<Grid version>-<build date>`, for example `4.53.0-20261117`. See the [Tagging Convention](https://github.com/SeleniumHQ/docker-selenium/wiki/Tagging-Convention).

## Before you start

- Upstream Selenium has published the release on GitHub, including the server jar.
- CI on `trunk` is green.
- Pull requests that should be in the release are merged.

## 1. Prepare the release

Run [Release Preparation](https://github.com/SeleniumHQ/docker-selenium/actions/workflows/release-preparation.yml) (`release-preparation.yml`) with `grid-version` set to the new version, for example `4.53.0`.

It runs these Makefile targets:

- `update_release_version`: sets `BASE_VERSION`, `BASE_RELEASE`, `VERSION`, `BINDING_VERSION` and `BASE_VERSION_NIGHTLY` in the `Makefile`.
- `update_selenium_version_matrix` and `update_browser_versions_matrix`: refresh the version tables in `CHANGELOG/`.
- `update_go`: updates the Go toolchain version.

It opens, or updates, the pull request `[build] Update Selenium Grid <version>` from the branch `release-preparation`.

Review the pull request, wait for CI to pass, then merge it.

## 2. Deploy

Run [Deploys](https://github.com/SeleniumHQ/docker-selenium/actions/workflows/deploy.yml) (`deploy.yml`) on `trunk`. The default inputs do a normal release.

You can also start it by pushing a commit to `trunk` whose message contains `[deploy]`. Add `[prerelease]` to mark the GitHub release as a prerelease.

Useful inputs:

| Input | Use | Default |
|---|---|---|
| `version` | Use a specific Selenium version instead of the latest stable one. | empty (latest stable) |
| `build-date` | Use a specific build date in the tag (`YYYYMMDD`). | empty (upstream build date) |
| `skip-test` | Skip the tests. Use only to redo a release that already passed. | `false` |
| `skip-build-push-image` | Skip building and pushing images. | `false` |
| `skip-commit` | Do not commit the tag updates to `trunk`. | `false` |

What it does:

1. Builds and tests all images (`build-test.yml`), unless `skip-test` is set.
2. Works out the tags:
    - `NEXT_TAG` is `<BASE_VERSION>-<build date>`.
    - `LATEST_TAG` is the previous release, from `git describe --tags`.
3. Runs `update_tag_in_docs_and_files.sh LATEST_TAG NEXT_TAG`. It:
    - replaces the old tag and date across the repository;
    - bumps `version` and `appVersion` in `charts/selenium-grid/Chart.yaml`;
    - fails if the chart's `values.yaml` defaults were not updated.
4. Regenerates the chart docs and builds the chart. The rendered `k8s_*.yaml` manifests are attached to the GitHub release.
5. Publishes the images to Docker Hub and GHCR.
    - If the tests passed, it promotes the tested CI images to the release tags instead of building again.
    - Only `node-docker`, `node-kubernetes`, `standalone-docker` and `standalone-kubernetes` are rebuilt, because their `config.toml` contains the release tag.
    - Without tested images, it builds everything and pushes it.
6. Adds browser version tags, for example `node-chrome:<browser version>-<release tag>`.
7. Updates the browser version matrix and the versions shown on Docker Hub.
8. Deletes the `nightly` tag and release.
9. Commits `[ci] Update tag <tag> in docs and files` to `trunk`, with `[skip test]` in the message.
10. Creates the GitHub release `<version>-<date>`. The notes come from `generate_release_notes.sh`.
11. Updates the Docker Hub descriptions (`update-dockerhub-description.yml`), from the files in `docs/docker-hub/`. This step fails if the newest `CHANGELOG/<grid version>/` folder is missing a browser. Step 4 fixes that.

## 3. Helm chart release

This runs on its own. The commit from step 2 changes `charts/selenium-grid/Chart.yaml`, which triggers [Helm Chart Release](https://github.com/SeleniumHQ/docker-selenium/actions/workflows/helm-chart-release.yml) (`helm-chart-release.yml`). It:

- tests the chart;
- pushes it to `oci://registry-1.docker.io/selenium` (`make chart_release`);
- publishes it to the Helm repository with chart-releaser;
- commits `[ci] Update chart <version> changelog`.

Check that it finished.

## 4. Images for older browser versions

These workflows rebuild Node and Standalone images for older browser versions on top of the new Grid release.

Run [`release-all-browser-versions.yml`](https://github.com/SeleniumHQ/docker-selenium/actions/workflows/release-all-browser-versions.yml). It starts the four browser workflows below with the same inputs. Do not also start them yourself, or each browser builds twice.

- [`release-chrome-versions.yml`](https://github.com/SeleniumHQ/docker-selenium/actions/workflows/release-chrome-versions.yml)
- [`release-chrome-for-testing-versions.yml`](https://github.com/SeleniumHQ/docker-selenium/actions/workflows/release-chrome-for-testing-versions.yml)
- [`release-edge-versions.yml`](https://github.com/SeleniumHQ/docker-selenium/actions/workflows/release-edge-versions.yml)
- [`release-firefox-versions.yml`](https://github.com/SeleniumHQ/docker-selenium/actions/workflows/release-firefox-versions.yml)

Run a single browser workflow only to redo one browser.

Inputs to set:

| Input | Value |
|---|---|
| `grid-version` | The new Grid version, for example `4.53.0`. |
| `push-image` | `true`. The default is `false`, which only builds and tests. |
| `pr-changelog` | `true` (default). |

The single browser workflows also have `build-date`. Its default is updated by the deploy commit, so it already matches the new release tag. `release-all-browser-versions.yml` does not pass it, so the default is used.

Keep the default `browser-versions` list. It leaves out versions that cannot be installed on the current base image.

When the images are pushed, `create-changelog-pr.yml` opens the pull request `[ci] CHANGELOG for Node/Standalone browser versions with Grid <version>` from the branch `browser-node-changelog`. Each browser run adds a commit to it with `CHANGELOG/<grid version>/<browser>_<version>.md`, the refreshed version matrix and a regenerated `docs/docker-hub/_versions.json`.

If some versions fail, rerun the failed jobs. A rerun adds the missing files to the same pull request.

Merge the pull request after all four browser runs have finished. Do this for every release: the Docker Hub descriptions read their browser versions from the newest `CHANGELOG/<grid version>/` folder, and fail if a browser is missing from it. After the merge, check that [Update Docker Hub descriptions](https://github.com/SeleniumHQ/docker-selenium/actions/workflows/update-dockerhub-description.yml) passed on `trunk`. If it did not, run it by hand.

## After the release

- Check the [GitHub release](https://github.com/SeleniumHQ/docker-selenium/releases) and its notes.
- Check the new tags on [Docker Hub](https://hub.docker.com/u/selenium).
- Check that the `[ci]` commits landed on `trunk`.

## Other publishing workflows

These run on a schedule and are not part of a release:

- `nightly.yml` (daily): builds against Selenium nightly and publishes the `nightly` images, the `1.0.0-nightly` chart, and a `nightly` GitHub prerelease.
- `update-dev-beta-browser-images.yml` (every 2 days): publishes the `dev`, `beta` and `canary` browser images.

## Commit message markers

| Marker | Effect |
|---|---|
| `[deploy]` | A push to `trunk` starts a release. |
| `[prerelease]` | With `[deploy]`, marks the GitHub release as a prerelease. |
| `[skip ci]` | Skips CI. |
| `[skip test]` | Skips the tests. |
