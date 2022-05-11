# Setting up the development environment

This is specifically for developers & testers (who know what they are doing!) who want to set up Electrum in a development environment. Currently the whole project is in a pre-release state, so this is the only way to get it running as of now. (If you're reading this in the future and there's a stable release, make sure to tell someone to update this part of the wiki)

## Install Rust

Follow the instructions at [rustup.rs](https://rustup.rs/)

You probably want Nightly, so run

```
$ rustup default nightly
```

## Install OpenJDK 17+

If you don't already have it, you can install that from [Adoptium](https://adoptium.net/).

## Clone & Run

If you don't have Git on your computer, you're probably in the wrong place as this guide is for developers.

Anyways;

```
$ git pull git@github.com:wgpu-mc/wgpu-mc.git
$ cd wgpu-mc
$ ./gradlew runClient
```