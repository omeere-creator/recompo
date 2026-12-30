# Recompo

Application web (PWA) de suivi musculation et nutrition, installable sur iPhone.

## Ce que fait l'app

- **Aujourd'hui** : l'activité prévue selon la semaine type, la semaine du programme et sa phase, la régularité (séances de la semaine, semaines complètes d'affilée), les jauges nutrition, la pesée du matin et, le dimanche, le tour de taille.
- **Programme haut du corps** : 3 séances en salle par semaine. A (lundi) : chest press, tirage vertical, développé incliné, tirage horizontal, élévations latérales, curl marteau + triceps poulie, crunch poulie. C (mercredi) : tractions assistées, landmine press, rowing appui poitrine, écarté poulie, élévation latérale poulie, oiseau, curl marteau + triceps poulie, relevé de genoux. D (vendredi) : tirage horizontal, écarté poulie, élévations latérales, face pull, curl marteau + triceps poulie, crunch poulie, relevé de genoux.
- **Diagnostic du 29/12/2026 (médecin du sport)** : surcharge sacro-iliaque gauche ; renforcement lombaire / sacro-iliaque et moyen fessier gauche. Le renfort inclut donc le bird dog (phase 1) et le gainage latéral (sur les genoux en phase 2, sur les pieds en phase 3).
- **Journées passées** : sur l'écran Aujourd'hui, la flèche ‹ permet de revenir sur hier ou les jours précédents pour encoder la séance ou l'activité, le renfort, les aliments, les compléments et la pesée de ce jour-là.
- **Cardio** : en fin de séance A (lundi), 8 intervalles de 30 s rapides / 90 s lentes sur vélo elliptique ; en fin de séance D (vendredi), 25 min d'endurance sur vélo elliptique. Bouton minuteur sur chaque exercice chronométré.
- **Échauffements** : deux versions par séance, qui alternent chaque semaine (marche, vélo elliptique ou ergomètre à bras, puis activation des épaules, du haut du dos ou des fessiers selon la séance).
- **Jours de repos** : dans l'onglet Séance, un jour sans séance prévue affiche « Repos » (ou le padel) au lieu d'une séance par défaut.
- **Design** : thème clair et aéré. L'écran Aujourd'hui montre d'abord la séance et le renfort (avec la série de jours d'affilée), puis un anneau des calories restantes avec les barres de protéines, glucides, lipides et eau.
- **Compléments** : sur l'écran Aujourd'hui, une case à cocher par complément (créatine, magnésium, whey ; collagène + vitamine C à activer dans Réglages), avec le nombre de jours de créatine d'affilée.
- **Séance** : 6 séances au choix.
  - Salle A : pectoraux, épaules, abdos (serratus punch, chest press, développé incliné, tirage vertical, élévations latérales, écarté poulie, crunch poulie).
  - Salle B : bas du corps et fessiers, adaptée au trochanter (isométrie contre le mur, presse, hip thrust, soulevé de terre jambes tendues, leg curl, Pallof press, mollets).
  - Salle C : épaules, dos, abdos (serratus punch, développé épaules, rowing poitrine appuyée, élévation à la poulie, oiseau, écarté poulie, relevé de genoux).
  - Maison abdos : 20 minutes, tapis et kettlebell.
  - Maison haut et Maison bas : 20 minutes avec haltères, kettlebell et TRX.

  Pour chaque exercice : un pictogramme du matériel, le réglage de la machine, les consignes pas à pas, un bouton pour prendre en photo ta propre machine, un lien vers des images. Chaque série se valide d'une touche (✓) et lance le minuteur de repos. L'app propose la charge du jour à partir de ta dernière séance :
  - haut de la fourchette atteint sur toutes les séries : charge augmentée ;
  - sinon : même charge, une répétition de plus ;
  - douleur au-dessus de 3/10 la fois précédente : charge réduite.
  En fin de séance, tu notes la douleur à l'épaule et à la hanche. En semaine 8 (décharge), le nombre de séries est divisé par deux.
- **Renfort** : rééducation ciblée de la hanche, du bassin et du bas du dos, en 3 phases (calmer et poser la base, renforcer, préparer le ski). Chaque matin, tu notes ta douleur au réveil ; l'app te dit si tu continues, si tu réduis ou si tu peux passer à la phase suivante. Pour chaque exercice : consignes pas à pas, minuteur pour les maintiens, séries à cocher. Une carte « Soulager » regroupe automassage, étirements, pistolet de massage et position assise. Le bloc de renfort s'affiche aussi en tête de chaque séance du jour, et les séries cochées comptent aux deux endroits. Il est enregistré à part : il ne remplace pas la séance du jour.
- **Mode rééducation** (Réglages, activé par défaut depuis le 27 décembre 2026) : masque le CrossFit, le hockey, le HIIT et la course (le padel du mardi reste, avec des consignes) (les jours prévus deviennent des jours de repos), ainsi que le soulevé de terre jambes tendues, le goblet squat et la tenue valise ; le relevé de genoux devient un dead bug et le rameur une marche rapide. Rien n'est effacé : décocher le mode remet tout.
- **Semaine type** (depuis le 29 décembre 2026, tout en salle) : lundi midi séance A (haut 1), mardi soir padel, mercredi matin séance C (haut 2), jeudi midi séance B (bas + fessiers, 48 h après le padel), vendredi midi séance D (haut 3 : épaules, bras, abdos), samedi et dimanche repos (le dimanche peut rattraper une séance manquée). Le renfort hanche se fait chaque jour à la maison. Modifiable dans Réglages.
- **Calendrier** : chaque jour en vert (fait) ou en rouge (manqué), le taux de régularité du mois. Touche un jour pour voir la séance ou marquer le hockey, le HIIT ou la course comme faits.
- **Nutrition** : recherche dans une base de 164 aliments avec macros automatiques, estimation par IA facultative (clé Claude dans Réglages), menu différent chaque jour de la semaine (quantités crues, sans poisson), tableau du jour (calories, protéines, glucides, lipides, fibres : mangé, cible, reste), repas types et aliments à ajouter d'une touche, aliments personnels.
- **Mesures** : poids moyen sur 7 jours, courbes par semaine, tour de taille, conseil d'ajustement.
- **Réglages** (roue dentée en haut à droite) : semaine type, date de début, cibles, export et restauration des données.

## Mise en ligne sur GitHub Pages

1. Connecte-toi sur github.com.
2. En haut à droite, clique sur **+**, puis **New repository**.
3. Dans **Repository name**, tape `recompo`. Laisse **Public** coché (aucune donnée personnelle n'est dans le code ; tes données restent dans ton téléphone). Ne coche rien d'autre. Clique sur **Create repository**.
4. Sur la page du dépôt vide, clique sur le lien **uploading an existing file**.
5. Dépose les 6 fichiers : `index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`, `README.md`. Clique sur **Commit changes**.
6. Clique sur l'onglet **Settings** du dépôt, puis sur **Pages** dans le menu de gauche.
7. Sous **Build and deployment**, choisis **Source : Deploy from a branch**, puis la branche **main** et le dossier **/ (root)**. Clique sur **Save**.
8. Attends une à deux minutes et recharge la page : l'adresse de l'app s'affiche en haut, de la forme `https://<ton-pseudo>.github.io/recompo/`.

## Installation sur l'iPhone

1. Ouvre l'adresse dans **Safari** (pas Chrome).
2. Touche le bouton **Partager** (carré avec une flèche vers le haut).
3. Fais défiler et choisis **Sur l'écran d'accueil**, puis **Ajouter**.

Ouvre toujours l'app depuis cette icône : c'est là que tes données sont conservées. L'app fonctionne aussi sans réseau à la salle, une fois ouverte une première fois.

## Photos des machines

Dans une séance, touche **📷 Photo de ma machine** sous un exercice et photographie la machine de ta salle. La photo remplace le pictogramme. Touche-la pour l'agrandir. Les photos restent dans le téléphone et ne sont pas incluses dans l'export.

## Sauvegarde

Sauvegarde automatique : une fois par jour, à l'ouverture, Recompo copie toutes tes données dans le fichier `recompo-sauvegarde.json` du dépôt privé de synchronisation. L'historique du dépôt garde chaque version. Le jeton doit avoir la permission **Contents : Read and write**. Réglages → Sauvegarde → **Restaurer depuis GitHub** recharge la dernière copie, par exemple sur un nouveau téléphone.


Réglages → **Exporter mes données** crée un fichier `recompo-AAAA-MM-JJ.json` à enregistrer dans Fichiers ou iCloud Drive. **Restaurer une sauvegarde** le recharge, par exemple sur un nouveau téléphone. Fais un export toutes les 2 à 4 semaines.

## Mettre à jour l'app

Dans le dépôt, **Add file → Upload files**, dépose le nouvel `index.html`, puis **Commit changes**. Si la nouvelle version n'apparaît pas, ferme complètement l'app (balaye-la vers le haut) et rouvre-la. Pour forcer la mise à jour, change `recompo-v1` en `recompo-v2` dans `sw.js`.

## Cibles et conseils

Cible du jour = calories d'un jour sans sport + supplément de l'activité (Réglages → Cibles nutrition). L'activité du jour se change en haut de Nutrition. « Que manger maintenant » répartit ce qu'il reste entre les repas non notés et calcule les quantités.

## Import Santé

Le raccourci iPhone « Recompo Santé » copie poids, masse grasse, calories actives, exercice et pas. Dans Aujourd'hui → Santé, montre et balance : Lancer, puis Coller. Le guide de création est dans la même carte.

## Activités et balance

Calendrier → Mes activités : tableau sur 7 jours, 4 ou 12 semaines. Mesures → Ma balance : mesures, lecture automatique et explication par IA (clé Claude dans Réglages).

## Synchronisation automatique

Le raccourci iPhone envoie son texte dans le ticket n° 1 d'un dépôt GitHub privé (PATCH /repos/PSEUDO/DEPOT/issues/1, champ body). Recompo le lit à chaque ouverture. Dépôt et jeton se règlent dans Réglages.
