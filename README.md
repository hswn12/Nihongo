# 日本語 Nihongo V2 — vocabulaire N5 à N3

## Ce que contient cette version
- PWA installable sur iPhone via Safari et « Sur l'écran d'accueil ».
- Style japonais sobre (washi ivoire, rouge vermillon, encre).
- Bibliothèque avec recherche et filtres N5/N4/N3.
- Cartes de révision JP→FR et FR→JP.
- Exercice de production au clavier japonais : kanji ou kana acceptés.
- Exemples de phrases et traductions.
- Répétition espacée simple, statistiques et ajout de mots.
- Import/export JSON et stockage local.
- Cache hors ligne après première visite.

## Installation gratuite sur iPhone
1. Télécharge et décompresse `nihongo_v2.zip`.
2. Crée un compte GitHub gratuit sur https://github.com/.
3. Crée un dépôt public (par exemple `nihongo`).
4. Envoie tous les fichiers et dossiers du projet à la racine du dépôt. Il faut conserver `data/vocab.json` dans le dossier `data`.
5. Dans le dépôt : Settings → Pages → Build and deployment → Deploy from a branch → `main` → `/ (root)` → Save.
6. Attends le lien GitHub Pages, puis ouvre-le dans Safari sur l'iPhone.
7. Dans Safari : bouton Partager → Ajouter à l'écran d'accueil → Ajouter.
8. Ouvre l'icône Nihongo. La première visite nécessite internet ; le cache permet ensuite un usage hors ligne.

## Activer le clavier japonais iOS
Réglages → Général → Clavier → Claviers → Ajouter un clavier → Japonais.
Choisis Kana ou Romaji. Dans le champ d'écriture, touche le globe du clavier pour basculer en japonais.

## Données et sauvegarde
Les mots personnalisés et la progression sont conservés dans localStorage du navigateur sur cet appareil. Dans Dictionnaire, utilise « Exporter JSON » régulièrement. L'import restaure une sauvegarde.
Attention : effacer les données de Safari peut effacer la progression locale.

## Base de vocabulaire : point essentiel
Le projet embarque une sélection de départ de 69 entrées. Elle est utile pour tester l'application, mais **ne constitue pas une liste exhaustive du JLPT**.
Les niveaux JLPT N5/N4/N3 ne sont pas des étiquettes officielles assignées à chaque mot par une liste publique exhaustive. Le JLPT a retiré ses anciennes spécifications de contenu en 2010 ; les listes disponibles sont des estimations éditoriales. Il faut donc construire une base étendue, vérifier chaque traduction et indiquer la provenance.

### Sources à étudier pour enrichir la base
- JMdict / EDRDG : https://www.edrdg.org/jmdict/j_jmdict.html
- Licence EDRDG : https://www.edrdg.org/edrdg/licence.html
  Vérifie les conditions de redistribution, attribution, partage à l'identique et procédure de mise à jour avant d'intégrer le corpus. Prévoir un écran « Sources » dans l'application.
- Tatoeba : https://tatoeba.org/en/downloads
  Les données de phrases sont proposées notamment sous CC BY 2.0 FR, avec une partie en CC0. Respecter l'attribution et les licences individuelles des audios.
- Explication des listes JLPT non officielles : https://jlpt.yamato-kenkou.com/lists/

### Format JSON attendu
Chaque mot est un objet avec les champs :
`id`, `kanji`, `kana`, `romaji`, `fr`, `level`, `type`, `example`, `exampleFr`, `alternatives`.
Pour ajouter un grand corpus, enrichir `data/vocab.json` en conservant ce format. Les champs `correct`, `wrong`, `due` sont ajoutés localement à la progression.

## Limites connues
- Pas de correction manuscrite, audio ni reconnaissance vocale.
- La correction accepte actuellement kanji/kana exacts après normalisation Unicode et espaces ; les synonymes français ne sont pas utilisés pour noter.
- Les traductions et niveaux de la sélection initiale doivent être revus avant d'en faire une ressource de référence.
- Aucun service payant ou compte applicatif n'est requis ; GitHub Pages est un hébergement tiers gratuit soumis à ses conditions et limites.
