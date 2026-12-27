# relay-init

> [!WARNING]  
> Work in progress. Not yet production-ready.

A minimal init service that reads Tor relay identity keys injected into a VM at runtime using EFI variables.

This repo is built and published as a GitHub Pages site which is a fully-featured Alpine Linux package mirror.

## Usage
Configuring as part of an `apko` build manifest:
```yaml
contents:
  repositories:
    - https://emeraldonion.github.io/relay-init/packages
  keyring:
    - https://raw.githubusercontent.com/emeraldonion/relay-init/refs/heads/main/melange.rsa.pub
  packages:
    - relay-init
```
