# Margin for Mac

[![A SQL abbreviation and its CREATE TABLE preview in Margin for Mac](https://tayler-id.github.io/margin-app/site/banner.jpg)](https://tayler-id.github.io/margin-app/)

Margin is a Markdown notebook for **macOS 26 Tahoe or later**. Press **Control-Option-N** in any app to find or write a note. Open a folder of Markdown files. Margin completes table and column names in SQL and expands HTML and CSS with Emmet.

[Website](https://tayler-id.github.io/margin-app/) · [16-second tour](https://tayler-id.github.io/margin-app/site/tour.mp4) · [Try SQL and Emmet](https://tayler-id.github.io/margin-app/#demo) · [Guide](https://tayler-id.github.io/margin-releases/) · [Features](https://github.com/tayler-id/margin-app#features) · [Source code](https://github.com/tayler-id/margin-app) · [Latest download](https://github.com/tayler-id/margin-releases/releases/latest) · [Release notes](https://tayler-id.github.io/margin-releases/#/whats-new)

## Install and open Margin

```sh
brew install --cask tayler-id/margin/margin
open -a Margin
```

Homebrew installs the signed, notarized app and adds the `margin` command to your path. You can also [download the zip](https://github.com/tayler-id/margin-releases/releases/latest), unzip it and drag Margin to Applications.

Choose **Use ~/Documents/Margin** or **Choose Folder…**, type `Groceries` and press **Command-Return**. Type `- [ ] Buy coffee` and press **Command-2** to see your first task in the preview. [Follow the walkthrough](https://tayler-id.github.io/margin-releases/#/install).

## Update

Choose **Check for Updates…** in Margin's menu, or quit Margin and run both commands.

```sh
brew update
brew upgrade --cask --greedy tayler-id/margin/margin
```

## Uninstall

Run `brew uninstall --cask margin`. Your notes stay in their folder. The optional `--zap` flag also removes local snapshots and backups.

[Installation help](https://tayler-id.github.io/margin-releases/#/troubleshooting) · [Report a bug](https://github.com/tayler-id/margin-app/issues/new/choose) · [Report a vulnerability](https://github.com/tayler-id/margin-app/security/advisories/new)

## Verify a download

Download the zip and the matching `.sha256` file from the [same release](https://github.com/tayler-id/margin-releases/releases/latest). In the folder containing both files, run the following command for 0.1.11.

```sh
shasum -a 256 -c Margin-0.1.11.zip.sha256
```

Check that it prints `Margin-0.1.11.zip: OK` before opening the archive.

This repository hosts the downloads, the guide and the update feed. To build the app or contribute, use [tayler-id/margin-app](https://github.com/tayler-id/margin-app).
