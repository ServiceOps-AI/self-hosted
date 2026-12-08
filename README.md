# ServiceOps self-hosted

Installez ServiceOps sur votre propre serveur. Ce dépôt publie les paquets d'installation, les mises à jour et les notes de version. Le code source n'y figure pas.

*Install ServiceOps on your own server. This repository publishes the installation packages, the updates and the release notes. It does not contain the source code.*

## Installer / Install

Téléchargez le paquet de la [dernière version](https://github.com/ServiceOps-AI/self-hosted/releases/latest), puis :

*Download the package of the [latest release](https://github.com/ServiceOps-AI/self-hosted/releases/latest), then:*

```bash
sha256sum -c serviceops-<version>.tar.gz.sha256
tar -xzf serviceops-<version>.tar.gz
cd serviceops-<version>
sudo ./install.sh
```

Les images sont publiques (`ghcr.io/serviceops-ai/backend`, `ghcr.io/serviceops-ai/frontend`) : aucun compte GitHub n'est nécessaire. Pour un serveur sans accès à Internet, prenez le paquet `-offline`, qui contient les images.

*The images are public: no GitHub account is needed. For a server without Internet access, use the `-offline` package, which includes the images.*

## Mettre à jour / Update

**Paramètres → Mises à jour**, ou `sudo serviceops update --latest`.

*Settings → Updates, or `sudo serviceops update --latest`.*

## Versions

Les versions suivent la date de publication : `26.12.9` pour le 9 décembre 2026, puis `26.12.9.1`, `26.12.9.2` pour les publications suivantes du même jour.

*Versions follow the release date: `26.12.9` for 9 December 2026, then `26.12.9.1`, `26.12.9.2` for later releases the same day.*

## Documentation

- [Français](https://docs.serviceops.one/fr/self-hosting/overview/)
- [English](https://docs.serviceops.one/en/self-hosting/overview/)

Une licence ServiceOps est nécessaire pour l'utilisation en production : [serviceops.one](https://serviceops.one).

*A ServiceOps licence is required for production use: [serviceops.one](https://serviceops.one).*
