
<p align="center">
  <img src="wordcraft-nightly.ico" alt="WordCraft logo" width="160">
</p>

# WordCraft for YunoHost [EN] 

YunoHost package for [WordCraft](https://github.com/storytold/wordcraft), an open-source word processor (.docx) that runs in the browser via WebAssembly.

This package downloads the official web release (`wordcraft-web-<version>.zip`) and serves it with NGINX.

## Installation

```sh
yunohost app install https://github.com/yolateng0/wordcraft_ynh
```

## SSO and LDAP

WordCraft does not have user accounts. Authentication is handled by the YunoHost SSO portal, backed by the server’s LDAP directory.

- By default, the app is available to **YunoHost users** (`all_users` permission).
- You can restrict access to a group or make the app public, either during installation or later. See [doc/ADMIN_fr.md](doc/ADMIN_fr.md).

## Updating to a New Version of WordCraft

1. In `manifest.toml`, update the version in `url` (the `vX.Y.Z` tag and the filename).
2. Update `sha256` using the `wordcraft-web-X.Y.Z.zip` entry in the release’s `SHA256SUMS.txt` file.
3. Update `version` (for example, `0.18.1~ynh1`).
4. On the server, run: `yunohost app upgrade wordcraft -u https://github.com/yolateng0/wordcraft_ynh`

## License

The package is MIT-licensed; WordCraft is licensed under MIT OR Apache-2.0.# WordCraft pour YunoHost
...

 # WordCraft pour YunoHost [FR]
Paquet YunoHost pour [WordCraft](https://github.com/storytold/wordcraft), un traitement de texte
open source (.docx) qui tourne dans le navigateur via WebAssembly.

Ce paquet télécharge la release web officielle (`wordcraft-web-<version>.zip`) et la sert avec NGINX.

## Installation

```
yunohost app install https://github.com/yolateng0/wordcraft_ynh
```

## SSO et LDAP

WordCraft n'a pas de comptes utilisateurs : l'authentification est assurée par le portail SSO de
YunoHost, adossé à l'annuaire LDAP du serveur.

- Par défaut, l'app est réservée aux **utilisateurs YunoHost** (permission `all_users`).
- On peut la restreindre à un groupe ou la rendre publique à l'installation ou plus tard,
  voir [doc/ADMIN_fr.md](doc/ADMIN_fr.md).

## Mise à jour vers une nouvelle version de WordCraft

1. Dans `manifest.toml`, changer la version dans `url` (tag `vX.Y.Z` et nom du fichier).
2. Mettre à jour `sha256` avec la ligne `wordcraft-web-X.Y.Z.zip` du fichier `SHA256SUMS.txt` de la release.
3. Mettre à jour `version` (ex. `0.18.1~ynh1`).
4. Sur le serveur : `yunohost app upgrade wordcraft -u https://github.com/yolateng0/wordcraft_ynh`

## Licence

Paquet sous licence MIT ; WordCraft est sous licence MIT OR Apache-2.0.
