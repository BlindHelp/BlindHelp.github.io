---
title: "soundWave pour NVDA - convertissez vos textes en fichiers audio plus vite que le temps réel"
permalink: /extensions-nvda/soundwave-convertisseur-texte-audio/
layout: post
author: BlindHelp
---

<footer>Publié le Samedi 12 Décembre 2026 - Dernière mise à jour le Dimanche 27 Décembre 2026</footer>


# soundWave : Exportez vos textes en fichiers audio via NVDA

**soundWave** est une extension (*add-on*) pour le lecteur d'écran NVDA développée par **Andre Louis**. Elle permet de transformer rapidement n'importe quel texte (presse-papiers, fichier texte, dossier complet ou saisie directe) en fichier audio en utilisant les moteurs de synthèse vocale installés sur votre système.

Contrairement à un enregistrement classique en temps réel, soundWave exploite des chemins de rendu directs ou isolés pour générer des fichiers audio à haute vitesse, tout en laissant la parole en direct de NVDA et les sons de notification totalement indépendants.

---

## 📋 Fiche technique et téléchargement

* **ID de l'extension :** `soundWave`
* **Auteur / Éditeur :** Andre Louis
* **Version stable de référence :** `1.2.19` *(Note : le dépôt officiel propose des évolutions jusqu'à la version `1.3.1`)*
* **Date de publication :** 12/12/2026
* **Compatibilité NVDA :** Version minimale `2025.1` — Dernière version testée `2026.3`
* **Licence :** [GPL v2](https://www.gnu.org/licenses/gpl-2.0.html)
* **Sécurité (VirusTotal) :** 0 moteur antivirus sur 67 a détecté ce fichier comme malveillant ([Voir le rapport VirusTotal](https://www.virustotal.com/gui/file/60961dbdbf9fe6405f1965c3b6d7bb51f6eaeb9d8513e25d48b2272da346f664)).

### Liens utiles
* 📥 **Téléchargement direct (v1.2.19) :** [soundWave-1.2.19.nvda-addon](https://github.com/OnjLouis/soundWave/releases/download/v1.2.19/soundWave-1.2.19.nvda-addon)
* 💻 **Code source et dernières versions :** [Dépôt GitHub OnjLouis/soundWave](https://github.com/OnjLouis/soundWave)
* 💬 **Avis et discussions de la communauté :** [NVDA Add-on Datastore #9842](https://github.com/nvaccess/addon-datastore/discussions/9842)

---

## 🚀 Démarrage rapide (*Quick Start*)

1. Appuyez sur **`NVDA + Ctrl + =`** pour ouvrir la fenêtre principale de soundWave.
2. Choisissez le **synthétiseur** souhaité dans la liste.
3. *(Optionnel)* Définissez le dossier d'enregistrement de base (*Record base folder*). Par défaut, les fichiers sont enregistrés dans `Documents\SoundWave`.
4. Sélectionnez la **source d'entrée** (*Input source*) : presse-papiers (*Clipboard*), fichier texte (*Text file*), dossier de fichiers texte (*Folder of text files*) ou texte saisi/collé (*Typed/pasted text*).
5. Configurez les paramètres de la voix et utilisez le bouton **Test** (`Alt + T`) pour écouter un aperçu.
6. Choisissez le nom du fichier de sortie ainsi que le format, puis lancez le rendu (*Render*).
7. À la fin du traitement, consultez le résumé de génération (*Render Summary*).

> **Astuce d'accessibilité :** Dans les boîtes de dialogue de soundWave, appuyez sur **`F1`** (ou `Alt + H` dans les paramètres NVDA) pour ouvrir le manuel complet.

---

## ✨ Fonctionnalités principales

### 1. Entrées, sécurité des textes et formats de sortie
* **Sources multiples :** Presse-papiers, fichier unique, traitement par lots (*Batch input*) d'un dossier entier (les fichiers lisibles sont traités par ordre alphabétique et préfixés automatiquement par des numéros) ou éditeur manuel.
* **Sécurité des textes saisis (*Typed text safety*) :** L'éditeur s'ouvre vide pour éviter tout collage involontaire. Dès que vous validez le nom du fichier audio, soundWave sauvegarde automatiquement votre texte en UTF-8 (`.txt`) à côté du fichier audio avant même le début du rendu, sans jamais écraser un fichier existant.
* **Formats audio supportés :** Le format **WAV** est nativement pris en charge. Les formats **MP3, FLAC et M4A** sont disponibles dès lors que `ffmpeg` est installé et accessible dans le `PATH` de Windows.
* **Découpage intelligent (*Chunking*) :** Les longs textes sont traités par segments. Si un fichier WAV dépasse la taille maximale autorisée, soundWave génère automatiquement des fichiers numérotés par parties.

### 2. Gestion de la progression et isolation audio
* **Fenêtre de progression détaillée :** Affiche un bouton d'annulation (*Cancel*) et un bouton *Show details* indiquant le fichier en cours, le segment de texte, le temps écoulé, la durée audio générée et le facteur de vitesse par rapport au temps réel.
* **Rendu en arrière-plan :** Utilisez le bouton *Minimize*, `Alt + M` ou la touche `Échap` (*Escape*) pour masquer la fenêtre de progression (elle reste masquée dans `Alt + Tab`). Appuyez de nouveau sur `NVDA + Ctrl + =` pour la réafficher. Seul le bouton *Cancel* interrompt le rendu.
* **Indépendance de NVDA :** Pendant le rendu, vous pouvez continuer à utiliser NVDA ou même changer de synthétiseur actif sans perturber l'enregistrement en cours.

### 3. Nouveauté récente : le Mode Direct (*Live Mode* — v1.3.1)
Dans les versions récentes publiées sur GitHub, soundWave intègre un **Live Mode** :
* Après avoir choisi un synthétiseur, appuyez sur **`Alt + L`** au lieu d'OK.
* Dans l'éditeur qui s'ouvre : **`Ctrl + Entrée`** lit tout le texte, **`Ctrl + Maj + Entrée`** lit la sélection, **`Échap`** arrête la lecture, **`Ctrl + O`** ouvre un fichier, **`Ctrl + S`** sauvegarde le texte et **`Ctrl + R`** lance le rendu audio complet.

---

## ⚙️ Paramètres et modèles de nommage (*Naming Templates*)

Dans **Préférences > Paramètres > soundWave**, vous pouvez personnaliser le comportement par défaut :
* **Post-traitement de la hauteur (*Sonic-style pitch post-processing*) :** Permet de modifier la hauteur du fichier audio final sur une échelle de `0` à `100` (`50` = neutre, correspondant à une plage d'environ `-12` à `+12` demi-tons). *Nécessite `ffmpeg` compilé avec le support `rubberband`.*
* **Actions après rendu (*After rendering*) :** Ouvrir automatiquement le dossier de destination, lancer la lecture dans le lecteur multimédia par défaut (sous forme de liste de lecture pour les lots) ou afficher le résumé.

### Jetons disponibles pour les noms de dossiers et fichiers

| Jeton (*Token*) | Signification | Exemple de valeur |
| :--- | :--- | :--- |
| `%source%` | Nom de la source (presse-papiers, texte saisi, nom du fichier) | `Clipboard`, `Typed`, `chapitre_01` |
| `%engine%` | Nom du moteur de synthèse vocale | `Orpheus`, `SAPI5`, `Pocket TTS` |
| `%voice%` | Nom de la voix sélectionnée (ignoré proprement si inconnu) | `Synthetic Dave`, `Kirsten Two En Medium` |
| `%number%` | Numéro d'ordre (ajouté automatiquement pour les dossiers) | `01`, `02`, `03` |

**Modèles par défaut :**
* **Dossier de rendu unique (*Single render folder pattern*) :** `%engine% - %voice%`
* **Fichier de rendu unique (*Single file name pattern*) :** `%source%`
* **Dossier de lot (*Batch folder pattern*) :** `%engine% - %voice%`
* **Fichier de lot (*Batch file pattern*) :** `%number% - %source%`

---

## 🎙️ Synthétiseurs vocaux pris en charge

soundWave dispose d'une prise en charge spécialisée pour de nombreux moteurs, en plus de la capture générique NVDA :

* **SAPI5 :** Utilise les voix Microsoft SAPI5 installées (32 bits et 64 bits via un processus auxiliaire dédié). Respecte le taux d'échantillonnage par défaut de la voix (ou 22,05 kHz 16-bit mono par défaut).
* **Eloquence et IBMTTS :** Détecte automatiquement les bibliothèques configurées (y compris sur NVDA portable). Permet de régler précisément la langue, la variante, la fréquence (`8000`, `11025`, `22050 Hz`), la vitesse (`0–250`), la hauteur (*Pitch*), l'inflexion (*Inflection*), la taille de tête (*Head size*), la rugosité (*Roughness*) et le souffle (*Breathiness*) de `0` à `100`.
* **googleTtsForNvda :** Capture directement le flux audio PCM généré hors ligne sans passer par la parole en direct de NVDA.
* **Pocket TTS & Supertonic :** Découpage adaptatif des phrases longues pour éviter les erreurs de limite de modèle. Pocket TTS expose les réglages de sensibilité de fin de phrase (*EOS sensitivity*) et les étapes de raffinement (*Flow steps* de 1 à 10).
* **Dengjen Neural Voices & Sonata :** Utilise le moteur de rendu hors ligne direct en conservant les préférences de voix entre les deux extensions.
* **Loquendo TTS 7 :** Rendu direct via un processus 32 bits isolé préservant les balises de contrôle en ligne (*inline control tags*) et effets expressifs.
* **Orpheus & Orpheus Classic :** Capture dédiée pour éviter les coupures sur les longues pauses (Orpheus nécessite d'être le synthétiseur actif au lancement ; soundWave bascule temporairement NVDA sur un moteur de secours pendant le rendu). Avec *Orpheus Native* (v1.3.1+), réglage des pauses entre mots (*Word pause*), phrases (*Phrase pause*) et intonation.
* **Prose 2000, DECtalk & Keynote Gold (BestSpeech) :** Rendu isolé respectant les réglages matériels/logiciels natifs (vitesse, *Rate Boost*, volume, encodage).
* **Samsung Galaxy / TV Voices & Nokia TTS :** Découpage par phrases et normalisation de la ponctuation pour un rendu fluide.
* **Autres synthétiseurs NVDA (dont Ollama Speech, Rehnuma Awaz, eSpeak NG) :** Sélection hiérarchique du modèle (*Model*), de la langue (*Language*), de la voix (*Voice*) et de la variante (*Variant*).

---

## 🛠️ Installation

1. Téléchargez le fichier `.nvda-addon` depuis la page [Releases de GitHub](https://github.com/OnjLouis/soundWave/releases).
2. Ouvrez le menu **NVDA > Outils > Gestionnaire d'extensions** (*Add-on Manager*).
3. Cliquez sur **Installer...**, sélectionnez le fichier téléchargé et redémarrez NVDA lorsque cela vous est demandé.