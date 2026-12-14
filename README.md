# CENDRES — Paris, secteur 07

**[▶ Jouer à Cendres dans le navigateur](https://hamilalou.github.io/cendres/)** · Ordinateur, clavier et souris · WebGL 2 requis

Un FPS de survie en 3D créé par **Amilalou** avec l’aide de ChatGPT.

Le dernier pont s’est effondré. Dans une avenue de Paris en ruines, résistez à cinq vagues d’infectés en attendant les secours.

## Jouer hors ligne

Sur GitHub, ouvrez [index.html](index.html), puis cliquez sur le bouton de téléchargement du fichier (Download raw file).

Enregistrez le fichier avec l’extension `.html` et ouvrez-le dans Chrome, Edge ou Firefox avec WebGL 2 activé. Si le navigateur affiche du code, utilisez **Ctrl + S** pour enregistrer la page en HTML. Une fois téléchargé, le jeu fonctionne sans connexion, sans serveur et sans installation.

## Commandes par défaut

| Action | AZERTY | QWERTY |
| --- | --- | --- |
| Déplacement | ZQSD | WASD |
| Regarder autour de soi | Souris | Souris |
| Tirer / viser | Clic gauche / droit | Clic gauche / droit |
| Courir | Maj gauche | Maj gauche |
| Sauter ou passer la cinématique | Espace | Espace |
| Recharger | R | R |
| Onde de choc | F | F |
| Pause | Échap | Échap |

## La partie

- Trois difficultés et trois types d’infectés, avec un bonus à choisir entre deux vagues.
- Cinématique avec voix anglaise. Sous-titres français ou anglais dans **Paramètres → Audio**.
- Sauvegarde automatique dans le navigateur. **Continuer** reprend la partie en cours. **Nouvelle partie** la remplace et rejoue la cinématique.
- Les commandes, la sensibilité, le champ de vision et la qualité graphique sont réglables. Le mode **Équilibrée** adapte la résolution 3D à la fluidité. En cas de ralentissements, essayez **Basse**.

La sauvegarde reste liée au navigateur, au profil et à l’adresse de jeu. Une partie lancée depuis un fichier local et une partie en ligne ont des sauvegardes distinctes.

## Publication

La branche `gh-pages` contient la version en ligne. Le jeu est autonome et ne nécessite aucune compilation.

## Contenu et crédits

Le fichier `index.html` contient le code JavaScript, les shaders WebGL 2, les textures, les polices et la voix. Les autres sons sont synthétisés avec Web Audio. Aucun service externe n’est nécessaire au jeu.

Création et direction du projet — **Amilalou**, 2026. Réalisation assistée par ChatGPT. Voix synthétique produite avec Flite. Barlow Condensed et Bebas Neue sous SIL OFL 1.1, textes intégrés au fichier HTML.

Vous pouvez jouer gratuitement et partager le lien. Consultez la [licence](LICENSE) pour les autres usages.
