# Study Hub Quest

> A Java game packaged for browser-based play.

## Play

Open the project's [GitHub Pages site](https://suhailhashem.github.io/studyhubquest/) on a computer with a keyboard. The first launch may take up to a minute while the Java runtime loads.

| Control | Action |
| --- | --- |
| Arrow keys | Walk |
| Enter | Enter a building |

## How it works

- [StudyHubQuest.jar](StudyHubQuest.jar) — packaged Java game.
- [index.html](index.html) — web launcher using CheerpJ to run the JAR in the browser.
- The Hall of Fame is stored in an embedded [H2](https://h2database.com) SQL database (Java 11 runtime). If H2 can't start, the game falls back to a text file.
- Browser-based storage keeps the save and the database between refreshes.
- [classic.html](classic.html) — backup launcher with the previous version (text-file Hall of Fame, Java 8).

## Repository purpose

This repository contains the game distribution and its web launcher, rather than the original Java source tree.
