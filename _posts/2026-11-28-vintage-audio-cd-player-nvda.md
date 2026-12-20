---
title: "Vintage Audio CD Player - redécouvrez le plaisir des CD audio avec NVDA"
permalink: "/vintage-audio-cd-player-nvda/"
layout: post
author: BlindHelp
excerpt: "Présentation complète de l'extension NVDA Vintage Audio CD Player par Chris Gilland, un lecteur CD rétro simple, accessible et autonome."
---

<footer>Publié le Samedi 28 Novembre 2026</footer>

Développée par **Chris Gilland**, l'extension **Vintage Audio CD Player** transforme le lecteur CD de votre ordinateur en un lecteur de CD audio simple, chaleureux et nostalgique. Le concept est limpide : insérez un disque, appuyez sur *Lecture* (*Play*) et profitez de votre musique.

Ici, pas d'extraction (*rip*) ni de gravure : l'extension se concentre uniquement sur l'écoute, exactement comme les baladeurs CD de la fin des années 1980 et du début des années 1990. Elle en reprend même l'esthétique avec un grand capot qui occupe l'écran, une fenêtre circulaire transparente permettant de voir le disque tourner et un afficheur de style LCD indiquant le numéro et la durée des pistes.

Tout est intégré directement dans l'extension : grâce à son propre moteur de lecture, aucun logiciel tiers ne s'ouvre et rien d'inutile ne tourne en arrière-plan.

## Sommaire

* [Télécharger et installer l'extension](#télécharger-et-installer-lextension)
* [Démarrage rapide](#démarrage-rapide)
* [Écouter un disque](#écouter-un-disque)
* [Raccourcis clavier et contrôles](#raccourcis-clavier-et-contrôles)
* [Volume et mode Muet indépendants](#volume-et-mode-muet-indépendants)
* [Répétition et Modes de lecture](#répétition-et-modes-de-lecture)
* [Récupération automatique des titres](#récupération-automatique-des-titres)
* [Paramètres et personnalisation](#paramètres-et-personnalisation)
* [Fermer le lecteur](#fermer-le-lecteur)

---

## Télécharger et installer l'extension

* **Via NVDA (recommandé) :** Ouvrez le menu **NVDA > Outils > Add-on Store**, allez dans l'onglet *Extensions disponibles* et recherchez **Vintage Audio CD Player**.
* **En ligne :**
  * Consulter la fiche officielle sur le [NVDA Add-on Store](https://addonstore.nvaccess.org/?channel=stable&language=en&apiVersion=2026.3.2&addonId=vintageAudioCDPlayer)
  * Télécharger depuis le catalogue francophone [NVDA.FR](https://www.nvda.fr/a50?addon_id=vintageAudioCDPlayer)
  * Participer aux discussions ou laisser un avis sur le [dépôt communautaire GitHub NV Access](https://github.com/nvaccess/addon-datastore/discussions/13332)
* **Informations techniques :** Version actuelle `1.0` (canal *stable*) • Auteur : Chris Gilland • ID : `vintageAudioCDPlayer`.

---

## Démarrage rapide

* **Ouvrir et masquer le lecteur :** Appuyez sur `NVDA + Windows + Point-virgule (;)`.
* **Lecture en arrière-plan :** Fermer ou masquer la fenêtre (via le raccourci, le bouton *Fermer* / *Close* ou la croix de la fenêtre) n'arrête pas la musique. Le CD continue de tourner tranquillement.
* **Personnalisation du raccourci :** Ce raccourci est un geste NVDA standard. Vous pouvez le modifier à tout moment dans le dialogue *Gestes de commandes* (*Input Gestures*) de NVDA, sous la catégorie *Vintage Audio CD Player*. Avec l'aide à la saisie activée (`NVDA + 1`), appuyer sur la touche vous annoncera sa fonction sans l'exécuter.
* **Zéro configuration :** Si un CD est déjà dans le lecteur à l'ouverture, il est détecté immédiatement. Si vous insérez un disque alors que le lecteur est déjà ouvert, il est reconnu automatiquement.

---

## Écouter un disque

Dès qu'un CD est inséré, l'afficheur indique son nom et la liste des pistes (*Track List*) se remplit.

* **Lecture / Pause (*Play / Pause*, `Alt + P`) :** Lance la lecture à partir de la première piste. Pendant l'écoute, le bouton se transforme en *Pause* pour interrompre et reprendre exactement là où vous vous étiez arrêté.
* **Liste des pistes (*Track List*, `Alt + T`) :** C'est le cœur du lecteur. Utilisez les flèches *Haut* et *Bas* pour parcourir les morceaux, puis appuyez sur `Entrée` pour lancer immédiatement la piste sélectionnée (que le lecteur soit à l'arrêt, en pause ou déjà en cours de lecture).
* **Navigation entre les pistes :**
  * **Piste suivante (*Next Track*, `Alt + N`) :** Passe au morceau suivant.
  * **Piste précédente (*Previous Track*, `Alt + B`) :** Fonctionne comme sur une vraie platine CD. Si la piste est lancée depuis plus de quelques secondes, le raccourci la remet au début ; si vous êtes tout au début du morceau, il passe à la piste précédente.
* **Avance et retour rapide :** *Retour rapide* (*Rewind*, `Alt + R`) recule de 10 secondes et *Avance rapide* (*Fast Forward*, `Alt + F`) avance de 10 secondes pour retrouver un passage précis dans un long morceau.
* **Stop (*Stop*, `Alt + S`) :** Arrête la musique, désactive les modes *Répétition* (*Repeat*) et *Mode de lecture* (*Play Mode*), oublie la position actuelle et recale le lecteur au début de la première piste.
* **Éjecter (*Eject*, `Alt + J`) :** Arrête la lecture et ouvre le tiroir du lecteur. Si vous éjectez le disque manuellement, le lecteur s'arrête et revient à son état d'attente.

---

## Raccourcis clavier et contrôles

Vous pouvez naviguer d'un bouton à l'autre avec `Tab` et `Maj + Tab` (puis valider avec `Entrée` ou `Espace`), ou utiliser directement les raccourcis dédiés lorsque la fenêtre est au premier plan :

| Contrôle (FR / EN) | Raccourci clavier | Description |
| :--- | :--- | :--- |
| **Piste précédente** (*Previous Track*) | `Alt + B` | Revient au début de la piste ou à la précédente |
| **Retour rapide** (*Rewind*) | `Alt + R` | Recule de 10 secondes |
| **Lecture / Pause** (*Play / Pause*) | `Alt + P` | Lance ou met en pause la musique |
| **Stop** (*Stop*) | `Alt + S` | Arrête la lecture et réinitialise la position |
| **Avance rapide** (*Fast Forward*) | `Alt + F` | Avance de 10 secondes |
| **Piste suivante** (*Next Track*) | `Alt + N` | Passe au morceau suivant |
| **Éjecter** (*Eject*) | `Alt + J` | Arrête la musique et éjecte le CD |
| **Répétition** (*Repeat*) | `Alt + E` | Change le mode de répétition |
| **Mode de lecture** (*Play Mode*) | `Alt + D` | Alterne entre Désactivé, Aléatoire et Intro Scan |
| **Liste des pistes** (*Track List*) | `Alt + T` | Place le focus sur la liste des morceaux |
| **Volume** (*Volume*) | `Alt + V` | Place le focus sur le curseur de volume |
| **Muet** (*Mute*) | `Alt + M` | Coupe ou rétablit le son du lecteur |
| **Paramètres** (*Settings*) | *Aucun* | Accessible via `Tab` puis `Entrée` |
| **Fermer** (*Close*) | `Alt + C` | Masque la fenêtre du lecteur |

---

## Volume et mode Muet indépendants

* **Volume (*Volume*, `Alt + V`) :** Un curseur vertical contrôlable avec les flèches *Haut* et *Bas*. NVDA annonce le pourcentage à chaque modification.
* **Muet (*Mute*, `Alt + M`) :** Coupe le son sans interrompre la lecture du disque. Un second appui rétablit le volume exact que vous aviez défini.

> **Bon à savoir :** Le volume et le mode muet sont entièrement propres à l'extension. Ils ne modifient ni le volume général de Windows, ni celui de la synthèse vocale de NVDA.

---

## Répétition et Modes de lecture

### Répétition (*Repeat*, `Alt + E`)
Ce bouton fait défiler trois options annoncées vocalement :
1. **Répétition désactivée** (*Repeat off*) : mode par défaut.
2. **Répéter une piste** (*Repeat One*) : joue le morceau en cours en boucle.
3. **Répéter tout** (*Repeat All*) : relance l'intégralité du disque une fois terminé.

### Mode de lecture (*Play Mode*, `Alt + D`)
Trois comportements sont disponibles :
1. **Désactivé** (*Off*) : lecture linéaire classique (par défaut).
2. **Aléatoire** (*Shuffle*) : joue chaque piste du CD une fois dans un ordre aléatoire, puis s'arrête et repasse le mode sur *Désactivé* (*Off*).
3. **Intro Scan** (*Intro Scan*) : joue les 15 premières secondes de chaque piste avant de passer à la suivante. Une fois le dernier morceau parcouru, la lecture s'arrête et le mode revient sur *Désactivé* (*Off*). *(Appuyer sur Piste suivante / Next Track ou Piste précédente / Previous Track pendant un Intro Scan lance le morceau sélectionné en entier et désactive le mode).*

Modifier la répétition (*Repeat*) ou le mode de lecture (*Play Mode*) en cours de morceau ne relance jamais la piste : le changement s'applique simplement à la suite.

---

## Récupération automatique des titres

À l'insertion d'un disque, l'extension recherche discrètement le nom des pistes selon cet ordre de priorité :
1. La base de données en ligne **gnudb**.
2. La base de données en ligne **MusicBrainz**.
3. Les informations **CD-Text** gravées directement sur le disque.

Si aucun titre n'est trouvé, le lecteur reste silencieux à ce sujet et affiche simplement *Piste 1* (*Track 1*), *Piste 2* (*Track 2*), etc., accompagnées de leur durée.

Les titres récupérés sur Internet sont mis en cache sur votre ordinateur afin de ne plus nécessiter de connexion lors des écoutes suivantes. **Respect de la vie privée :** seuls l'identifiant du disque et la durée des pistes sont envoyés lors de la recherche ; aucune donnée personnelle ne quitte votre machine.

---

## Paramètres et personnalisation

Le bouton **Paramètres** (*Settings*) ouvre une boîte de dialogue dédiée. Rien ne change tant que vous n'avez pas validé : appuyez sur `Échap` ou **Annuler** (*Cancel*) pour conserver vos réglages actuels, ou sur **OK** pour enregistrer vos choix.

| Paramètre (FR / EN) | Valeur par défaut | Description et options disponibles |
| :--- | :--- | :--- |
| **Lecteur CD** (*Drive*) | Premier lecteur détecté | Permet de choisir le lecteur CD à utiliser si votre ordinateur en possède plusieurs (la liste est vide si aucun lecteur n'est détecté). Changer de lecteur en cours d'écoute arrête la musique et charge le nouveau périphérique. |
| **Recherche automatique des titres** (*Automatically look up track titles from the CD databases*) | Activé (coché) | Si cette option est décochée, aucune requête Internet ne sera envoyée. Les titres enregistrés directement sur le disque (*CD-Text*) restent lus dans tous les cas. |
| **Thème visuel** (*Theme*) | **Noir** (*Black*) | Modifie immédiatement la couleur de l'ensemble de la coque du lecteur tout en gardant les boutons parfaitement visibles et contrastés (17 thèmes disponibles, détaillés ci-dessous). |

### Liste des 17 thèmes disponibles (*Theme*)

* **Classiques et sobres :** Noir (*Black*), Rouge pompier (*Fire Engine Red*), Gris anthracite clair (*Light Charcoal Gray*), Blanc neige (*Snow White*), Bourgogne foncé (*Dark Burgundy*), Marron (*Brown*), Beige (*Beige*).
* **Pastels et vifs :** Rose bébé (*Baby Pink*), Bleu bébé (*Baby Blue*), Violet bébé (*Baby Purple*), Turquoise (*Turquoise*), Rose vif (*Hot Pink*).
* **Fluo et fantaisie :** Jaune néon fluo (*Fluorescent Bright Neon Yellow*), Vert néon fluo (*Fluorescent Bright Neon Green*), Bleu néon fluo (*Fluorescent Bright Neon Blue*), Violet néon fluo (*Bright Fluorescent Neon Purple*), et **Arc-en-ciel** (*Rainbow*, qui couvre la coque de taches rouge, orange, jaune, vert, bleu, indigo et violet).

---

## Fermer le lecteur

Pour masquer l'interface, utilisez `NVDA + Windows + ;`, le bouton **Fermer** (*Close*, `Alt + C`) ou la croix de la fenêtre. La musique continue de jouer en arrière-plan.

La lecture ne s'arrête véritablement que dans les cas suivants :

* Vous appuyez sur **Stop** (*Stop*), **Pause** (*Pause*) ou **Éjecter** (*Eject*).
* Vous retirez physiquement le disque du lecteur.
* Vous quittez NVDA ou désactivez l'extension.

Bonne écoute avec **Vintage Audio CD Player** !
