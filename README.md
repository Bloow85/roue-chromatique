Roue Chromatique d'Atelier (RYB) & Suite Figuriniste v4.4

[![Accéder à l'application](https://img.shields.io/badge/Lancer_l'Outil-En_Ligne-2ea44f?style=for-the-badge&logo=google-chrome&logoColor=white)](https://bloow85.github.io/roue-chromatique/)
[![Version](https://img.shields.io/badge/Version-4.4-blue?style=for-the-badge)](https://bloow85.github.io/roue-chromatique/)
[![Gratuit & Sans Pub](https://img.shields.io/badge/100%25_Gratuit-Sans_Publicit%C3%A9-lightgrey?style=for-the-badge)](https://bloow85.github.io/roue-chromatique/)
[![Buy Me A Coffee](https://img.shields.io/badge/Buy_Me_a_Coffee-Soutenir-orange?style=for-the-badge&logo=buy-me-a-coffee&logoColor=white)](https://buymeacoffee.com/Bloow85)

Outil web interactif 100 % gratuit et sans publicité conçu pour les peintres de figurines, modélistes, maquettistes et créateurs visuels. Il réunit directement dans le navigateur une roue chromatique double-disque traditionnelle d'atelier (RYB) et une Suite d'Atelier (convertisseur multi-marques et calculateur de dilution aérographe/pinceau).

Contrairement aux écrans qui fonctionnent par addition de lumière (RVB), la peinture physique obéit à la synthèse soustractive du cercle RYB (Red - Yellow - Blue / Rouge - Jaune - Bleu). L'application permet de construire des harmonies cohérentes, neutraliser vos ombres sans les salir, doser vos dilutions au millilitre ou à la goutte, anticiper l'OSL, convertir vos teintes entre marques et analyser vos photos de référence sur PC, tablette ou smartphone.

---

Accès Direct

- Application en ligne : https://bloow85.github.io/roue-chromatique/
- Installation requise : Aucune. Fonctionne directement dans votre navigateur sans création de compte ni serveur externe.

---

Fonctionnalités Principales (v4.4)

Ergonomie d'Atelier, Aide Interactive & Navigation Tactile
- Double espace de travail : Basculez instantanément entre la Roue Chromatique et la Suite d'Atelier depuis la barre supérieure.
- Guide Pratique intégré (`Aide`) : Modale pédagogique détaillant l'usage des codes `#HEX`, des harmonies, de l'OSL, de la loupe 1 px et des dosages de dilution.
- 7 boutons `?` contextuels : Chaque module dispose d'un encart explicatif dépliable directement dans sa carte.
- Infobulles `#HEX` et copie rapide : Cliquez ou touchez n'importe quelle pastille couleur pour copier son code `#HEX` exact dans le presse-papiers.
- Interface responsive : Adaptée aux écrans PC, tablettes et smartphones avec contrôle tactile fluide.

Disque Rotatif RYB & Base de Pots Dynamique (JSON)
- Palette rotative 12 secteurs (Drag & Drop fluide) : Faites pivoter le disque central librement à la souris ou au doigt, touchez directement un secteur ou utilisez les boutons pas-à-pas.
- Correspondances multi-marques : Recherche des teintes les plus proches selon la distance perceptuelle Redmean + HSL parmi Citadel, Vallejo / Prince August, The Army Painter et AK Interactive.
- Catalogue personnalisable : Importez votre propre fichier `peintures_db.json`, synchronisez une URL distante ou exportez votre base actuelle.

Harmonies Visuelles & Neutralisation Soustractive
- 5 accords automatiques : Complémentaire (`180°`), Opposé divisé / Split (`150° / 210°`), Triade (`120°`), Tétrade (`90°`) et Analogue (`30°`).
- 4 déclinaisons par teinte : Teinte pure, éclaircie (+ blanc), rompue (+ gris) et assombrie (+ noir).
- Neutralisation soustractive : Mélangez une couleur avec son opposée pour assombrir et désaturer naturellement vos ombres sans recourir au noir pur.
- Simulateur d'ambiance globale : Ajustez la saturation et la luminosité de la roue pour tester des rendus sombres (Grimdark) ou pastel avec mise à jour immédiate des pots recommandés.

Simulation Optique & OSL (Object Source Lighting)
- Réaction pigment / lumière : Prévisualisation sur sphère 3D simulée et pastilles de rendu selon la source choisie (Soleil, Flamme, Plasma Vert, Cyan Magic, Alarme).
- Repères d'application : Visualisation des zones d'absorption, de glacis intermédiaire et de rehauts d'arête.

Analyse de Photo de Référence, Zoom x4 & Loupe 1 px
- Zoom précis jusqu'à x4 : Molette de souris centrée sous le curseur ou pincement à deux doigts sur écran tactile.
- Déplacement libre (Pan & Drag) : Glissez sur l'image agrandie pour explorer les détails sans perdre votre cadrage ; un clic ou tap court prélève la couleur exacte à la pipette.
- Loupe à réticule circulaire : Agrandissement au survol avec viseur de précision de 1 pixel pour cibler les zones fines (yeux, gemmes, arêtes).
- Contrôles rapides : Mode N&B pour vérifier les valeurs et contrastes, Reset Zoom, Caler roue sur la teinte sondée et Changer de photo.

Assistant IA & Fiche de Recette (API Gemini — Optionnel)
- Analyse d'image : Extraction des teintes dominantes (cliquables pour caler la roue) et lecture de l'éclairage.
- Recette structurée en 4 étapes : Base, Ombrage/Lavis, Glacis et Rehauts adaptée au style choisi (Tabletop, Grimdark, Exposition, NMM) à partir des pots disponibles dans la base active.
- Copie en un clic : Export rapide de la fiche complète vers le presse-papiers.

Suite d'Atelier : Convertisseur Multi-Marques (5 Marques)
- Catalogue maître intégré : Vallejo, Citadel, AK Interactive, The Army Painter (Fanatic) et Scale75 (gammes mates et métalliques).
- Algorithme perceptuel Redmean + HSL : Calcule le pourcentage de proximité visuelle entre les 5 marques en séparant automatiquement les finitions mates et métalliques.
- Navigation rapide : Bouton Cibler pour basculer vers la marque d'un équivalent, recherche par nom, référence ou `#HEX`, et import/export de bases `.json`.

Suite d'Atelier : Calculateur de Dilution (Aérographe & Pinceau)
- Modes dédiés : Aérographe (choix du diamètre de buse : `0,2 mm`, `0,28 mm`, `0,35 mm`, `0,4 mm` avec pression indicative en PSI / bar) et Pinceau.
- Usages & viscosités : Aplat, Glacis/Filtre, Lavis/Ombrage, Effets/Dégradés fins ou Brossage à sec, calibrés selon la consistance du pot (Acrylique standard, Épaisse/Dense, Métallique).
- Dosage Peinture / Diluant / Retardateur : Calcul automatique en gouttes et millilitres (`1 ml ≈ 20 gouttes`), jauge visuelle des proportions, conseils d'établi et sauvegarde locale de Mémos d'atelier.

---

Démarrage Rapide & Configuration

1. Utiliser l'application immédiatement : Ouvrez https://bloow85.github.io/roue-chromatique/. Tous les modules d'atelier fonctionnent hors-ligne une fois la page chargée, sans aucun réglage obligatoire.
2. Activer l'Assistant IA Gemini (optionnel) : Votre clé API reste strictement stockée en local dans votre navigateur (`localStorage`) et n'est jamais transmise à un serveur tiers. Cliquez sur `API Gemini : À configurer` dans la barre supérieure, collez votre clé API Google AI Studio, sélectionnez le modèle (`gemini-2.5-flash` par défaut) puis cliquez sur Enregistrer.
3. Importer ou personnaliser un catalogue de peintures (optionnel) : Cliquez sur `Base pots` en haut de l'écran (ou utilisez les commandes du Convertisseur Multi-Marques), chargez un fichier `.json` local ou renseignez l'URL d'un JSON compatible puis cliquez sur Sync. Utilisez Exporter JSON pour sauvegarder vos pots (`brand`, `range`, `name`, `ref`, `hex`).

---

Structure du Dépôt

- `index.html` : Application complète autonome (interface, moteur chromatique RYB, simulation OSL, loupe, convertisseur, calculateur de dilution et catalogues intégrés).
- `peintures_db.json` : Base de données JSON des références de peintures utilisées pour la synchronisation et la personnalisation.
- `README.md` : Documentation complète du projet.

---

Rappels Théoriques d'Atelier

- Primaires, Secondaires & Tertiaires RYB : Les 3 couleurs primaires (Rouge, Jaune, Bleu) produisent par mélange les secondaires (Orange, Vert, Violet), puis les 6 tertiaires intermédiaires.
- Contraste vs Harmonie : Les accords complémentaires (`180°`) attirent l'œil sur un point focal (visage, arme, gemme), tandis que les accords analogues (`30°`) assurent des transitions douces et naturelles.

---

Propriété Intellectuelle & Droits d'Auteur

© 2026 Marc BRONKAERT (`bloow85`). Tous droits réservés.

Usage personnel, pédagogique et d'atelier non-commercial autorisé. Toute reproduction, modification non autorisée, redistribution ou exploitation commerciale sans accord écrit préalable de l'auteur est interdite.
