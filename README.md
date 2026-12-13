# Aube — réveil simulateur d'aube

Web app pour iPhone. Pendant une durée réglable avant l'heure du réveil, l'écran passe du noir au rouge, puis à l'orange, puis au blanc chaud. À l'heure du réveil, des chants d'oiseaux (synthétisés dans le navigateur, sans fichier audio) démarrent et montent doucement en volume.

## Mise en ligne avec GitHub Pages

1. Crée un dépôt sur ton compte GitHub perso (public, ou privé avec un abonnement qui permet Pages).
2. Mets à la racine : `index.html`, `manifest.webmanifest`, `apple-touch-icon.png`, `icon-192.png`, `icon-512.png`.
3. Dans le dépôt : Settings → Pages → Source « Deploy from a branch », branche `main`, dossier `/ (root)`.
4. Au bout d'une minute, l'appli est en ligne sur `https://<ton-pseudo>.github.io/<nom-du-depot>/`.

Sur l'iPhone : ouvre ce lien dans Safari, puis Partager → « Sur l'écran d'accueil ». L'appli s'ouvre alors en plein écran.

## Utilisation

- Règle l'heure, la durée de l'aube, la montée et le volume des oiseaux, le snooze et l'horloge de nuit.
- « Tester en 1 minute » joue tout le déroulé en accéléré (30 s d'aube, puis les oiseaux).
- « Activer le réveil » : l'écran devient noir. Touche-le pour voir l'état, ou pour désactiver le réveil (deux touches).
- Une page web ne peut pas rallumer un écran éteint : l'écran reste éveillé toute la nuit, mais entièrement noir. Laisse l'iPhone sur son chargeur, l'appli ouverte et au premier plan.
