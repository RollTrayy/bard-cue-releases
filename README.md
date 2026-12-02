# bard cue — versions publiées

Dépôt de publication de **bard cue**, l'application de bureau (hôte Rust + Tauri).
Il ne contient aucun code source : uniquement les fichiers installables et les
manifestes de mise à jour.

## Télécharger

Ouvrez l'onglet [Releases](../../releases/latest) et prenez le fichier de votre système :

- **macOS** (Apple Silicon) : image disque `.dmg`, installation manuelle.
- **Windows** : installateur `.exe` (NSIS).

## Mise à jour automatique

Les applications installées interrogent :

```
https://github.com/RollTrayy/bard-cue-releases/releases/latest/download/latest.json
```

Chaque version publiée porte un tag `vX.Y.Z` et joint les binaires des deux
plateformes ainsi que le manifeste. GitHub ne sert `latest` que pour la dernière
version **publiée** : un brouillon ou une pré-release ne sera jamais proposé aux
utilisateurs.
