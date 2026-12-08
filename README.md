# ServiceOps self-hosted

Packages, updates and release notes for running ServiceOps on your own server.
Paquets, mises à jour et notes de version de ServiceOps auto-hébergé.

## Install

Download the package from the [latest release](https://github.com/ServiceOps-AI/self-hosted/releases/latest):

```bash
sha256sum -c serviceops-<version>.tar.gz.sha256
tar -xzf serviceops-<version>.tar.gz
cd serviceops-<version>
sudo ./install.sh
```

Images are public on `ghcr.io/serviceops-ai`. For servers without Internet access, use the `-offline` package.

## Update

Settings → Updates, or:

```bash
sudo serviceops update --latest
```

## Versions

`YY.M.D`, then `.1`, `.2` for further releases on the same day.

## Documentation

[docs.serviceops.one](https://docs.serviceops.one/en/self-hosting/install/) · [Français](https://docs.serviceops.one/fr/self-hosting/install/)

A licence is required for production use: [serviceops.one](https://serviceops.one).
