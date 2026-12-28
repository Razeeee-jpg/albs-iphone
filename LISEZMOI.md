# A Link Between Screens sur iPhone

Il faut un PC Windows, un iPhone sous iOS 16 ou plus récent (puce A12 ou plus récente) et ta copie déchiffrée du jeu (`.3ds`, `.cci` ou `.cxi`).

1. Dans **Releases**, télécharge le zip `iphone-kit` le plus récent et décompresse-le.
2. Double-clique sur `INSTALLER.bat`. Il trouve ton jeu tout seul (Téléchargements, Bureau, Documents) ou te le demande. Compte quelques minutes la première fois.
3. Sideloadly s'ouvre avec l'app (ou sa page de téléchargement s'il n'est pas installé). Branche l'iPhone, entre ton compte Apple, clique sur **Start**.
4. Sur l'iPhone, ouvre l'app et touche **Jouer**. Le jeu est déjà dedans.

Avec un compte Apple gratuit, la signature est à refaire tous les 7 jours : refais seulement l'étape 3 avec `alinkbetweenscreens-iphone.ipa`. Tes sauvegardes restent.

Ce `.ipa` contient ton jeu : garde-le pour toi. Ne mets ni lui ni ton fichier de jeu sur GitHub.

Sur Mac ou Linux : `python3 iphone.py` à la place de l'étape 2.

## Bon à savoir

- Au premier lancement, iOS peut demander d'activer le mode développeur (Réglages, Confidentialité et sécurité) et de faire confiance à ton compte (Réglages, Général, VPN et gestion de l'appareil).
- Dans le jeu, **Menu** ouvre les réglages. **Restart** et **Quit** ferment l'app : rouvre-la.
- Le dossier `user` est visible dans Fichiers : sauvegardes, journaux (`logs`), packs de textures (`mods/textures`).
- Si le jeu s'arrête, l'accueil affiche pourquoi, avec un bouton pour envoyer le journal.
- Absents sur iOS : randomizer, Discord, mises à jour intégrées, codes de salon en ligne.
