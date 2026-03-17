# ⚡ Calculateur Electrique Residentiel

Outil web complet pour estimer le filage, les circuits et les fournitures d'un projet electrique residentiel au Quebec, conforme au Code canadien de l'electricite (CSA C22.1).

**[Demo en ligne](https://nibbler1250.github.io/calculateur-electrique/)**

## Fonctionnalites

### Calcul automatique
- Nombre de circuits par piece (prises, eclairage, chauffage)
- Calibre de fil selon l'amperage (AWG 14 a AWG 2/0)
- Longueurs de filage estimees (aller-retour + vertical)
- Dimensionnement du panneau electrique

### Circuits dedies
- Cuisiniere 50A / Four 30A / Secheuse 30A
- Chauffe-eau, lave-vaisselle, micro-ondes
- Borne VE 40A, thermopompe 40A, spa 50A DDFT
- Chaque circuit avec son calibre et voltage

### Liste de fournitures
- Fil NMD-90 (AWG 14, 12, 10, 8) avec longueurs
- Disjoncteurs par amperage
- Boites electriques, prises, interrupteurs
- Connecteurs, marrettes, plaques
- Estimation des quantites par piece

### Table de reference
- Charges maximales par calibre de circuit
- Amperage, voltage, type de fil
- Conforme aux normes CSA

## Utilisation

Ouvrir `index.html` dans un navigateur. Aucune dependance, aucun serveur requis.

1. Entrer la superficie et le nombre d'etages
2. Configurer les pieces (chambres, salle de bain, cuisine, etc.)
3. Activer les equipements dedies (VE, spa, thermopompe)
4. Cliquer **Calculer** pour obtenir le rapport complet

## Stack technique

- HTML/CSS/JavaScript vanilla (fichier unique)
- Theme sombre avec variables CSS
- Polices : DM Sans, DM Mono, Syne (Google Fonts)
- Responsive design
- Sauvegarde automatique des champs (localStorage)

## Normes

- Code canadien de l'electricite CSA C22.1
- Fil NMD-90 pour interieur, ACWU/TECK pour exterieur
- Connecteurs CO/ALR pour jonctions aluminium/cuivre
- Circuits DDFT ou requis par le code

## Licence

MIT
