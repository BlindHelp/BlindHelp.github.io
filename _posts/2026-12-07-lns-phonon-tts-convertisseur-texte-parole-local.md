---
title: LNS Phonon TTS - Convertisseur de texte en parole 100 % local
permalink: "/lns-phonon-tts-convertisseur-texte-parole-local/"
layout: post
author: BlindHelp
---


<footer>Publié le Lundi 7 Décembre 2026</footer>


# <span lang="es">LNS Phonon TTS</span> : Convertisseur de texte en parole 100 % local !

<span lang="es">**LNS Phonon TTS**</span> est une application portable pour Windows 10 et 11 (64 bits), créée par **Libardo Nova**, qui transforme du texte en parole **sans connexion Internet** (100 % hors ligne). Ce logiciel a été spécialement conçu et adapté pour être pleinement accessible avec les lecteurs d'écran tels que **NVDA**, **JAWS** ou le **Narrateur Windows**.

Un grand merci à **Libardo Nova** ainsi qu'à toute l'équipe de **TecnoConocimiento Accesible** pour le développement et le partage de cet outil gratuit avec la communauté des utilisateurs déficients visuels.

> **Remarque pour les utilisateurs de lecteurs d'écran :** L'interface du logiciel et les tutoriels originaux mentionnés ci-dessous sont en espagnol.

---

## Fonctionnalités clés du logiciel

* **100 % Portable :** Aucune installation requise.
* **Multilingue :** Prend en charge des voix dans plusieurs langues (français, espagnol, anglais, allemand, portugais, etc.).
* **Aperçu rapide :** Écoute immédiate du texte grâce à la touche **F5**.
* **Personnalisation audio :** Contrôle des pauses entre les signes de ponctuation, réglage précis de la vitesse et de la hauteur (ton) de la voix.
* **Exportation audio :** Permet d'enregistrer le résultat vocal directement au format `.wav`.
* **Accessibilité intégrée :** Annonces vocales de la progression lors de la génération des fichiers audio.
* **Support des modèles `.safetensors` :** Compatible avec les empreintes vocales clonées.

---

## Clonage vocal et récupération de voix (`.safetensors`)

En plus de la synthèse vocale classique, ce programme permet d'utiliser des voix personnalisées au format `.safetensors` *(note technique : il ne s'agit pas d'un fichier audio classique, mais d'un petit fichier de données mathématiques indiquant au logiciel comment imiter le timbre d'une voix)*.

### 1. Télécharger plus de 140 voix officielles (sans créer de compte)
Les créateurs du moteur Phonon (Gradium) mettent à disposition un catalogue public gratuit sur **Hugging Face** contenant plus d'une centaine de voix précalculées (dont 15 voix en français, 37 en anglais, 25 en espagnol, 13 en allemand, 12 en portugais, etc.) :
* Rendez-vous sur le dépôt officiel : [Catalogue gradium/phonon-voices sur Hugging Face](https://huggingface.co/gradium/phonon-voices).
* Sur la page principale du dépôt, vous pouvez consulter les tableaux listant les prénoms des voix françaises (par exemple *Augustin*, *Arnaud*, *Jules*, *Baptiste*, *Lucien*, *Marius*, etc.) ainsi que leur identifiant unique (**Voice ID**).
* Ouvrez ensuite l'onglet **Files and versions**, entrez dans le dossier **voices** et téléchargez le fichier `.safetensors` correspondant à l'identifiant choisi.

### 2. Créer vos propres voix
* **Via Gradium Studio :** Vous pouvez générer vos propres empreintes vocales en ligne à partir d'un extrait audio clair d'au moins 11 secondes sur le site [Gradium Studio](https://gradium.ai) (compatibles également avec l'extension Phonon TTS pour NVDA).
* **Clonage local :** L'outil permet également de convertir un court extrait audio (`.wav` d'environ 10 à 11 secondes) directement en fichier `.safetensors` utilisable hors ligne.

---

## Où placer les fichiers `.safetensors` et astuces pratiques

Pour tirer le meilleur parti de <span lang="es">LNS Phonon TTS</span> et faciliter la navigation avec un lecteur d'écran, voici comment installer vos nouvelles voix et quelques astuces utiles :

* **Emplacement des fichiers vocaux :** Une fois l'archive ZIP du programme décompressée, ouvrez le dossier principal de <span lang="es">LNS Phonon TTS</span> et repérez le sous-dossier dédié aux voix (généralement nommé `voices`, `voces` ou `models` selon la structure de l'archive, à l'endroit même où se trouvent les voix incluses par défaut). Copiez-y simplement vos fichiers `.safetensors`, puis redémarrez le logiciel (ou actualisez la liste des voix) pour qu'elles apparaissent.
* **Astuce lecteur d'écran (Renommer les fichiers) :** Sur Hugging Face, les voix portent des noms de code difficiles à comprendre à la synthèse vocale (ex. `Tek4tJXiX6_yvXq7.safetensors` pour la voix française *Augustin*). **Renommez vos fichiers avant de les utiliser** (par exemple : `FR - Augustin (Homme).safetensors` ou `ES - Candela (Femme).safetensors`). Vous les retrouverez ainsi instantanément dans la liste déroulante !
* **Astuce polyglotte (Voix multi-langues) :** Chaque fichier `.safetensors` ne contient que le *timbre* de la voix, pas la langue. Vous pouvez donc tout à fait sélectionner une voix française pour lire un texte en espagnol ou en anglais (et inversement) afin de donner un accent original ou d'utiliser votre voix favorite dans toutes les langues supportées.
* **Qualité du clonage :** Si vous créez votre propre empreinte vocale à partir d'un enregistrement, veillez à ce que l'extrait audio dure entre 10 et 15 secondes, sans musique de fond ni réverbération, et avec une diction naturelle.
* **Partage avec l'extension NVDA :** Les mêmes fichiers `.safetensors` que vous téléchargez ou créez fonctionnent aussi bien dans ce convertisseur autonome que dans l'extension **Phonon TTS pour NVDA**.

---

## <span lang="fr">Tutoriel vidéo et audio (en espagnol)</span>

Vous pouvez écouter et visionner la démonstration complète du logiciel directement sur YouTube :

* 💻 🧑‍🦯 [Regarder sur YouTube : <span lang="es">LNS Phonon TTS: Conversor de texto a voz 100% local!</span>](https://www.youtube.com/watch?v=YcvozhQvm6I)

---

## Téléchargements et ressources

Voici les liens directs partagés dans la publication originale (liens permanents) :

1. **Programme portable (fichier ZIP principal) :** [Télécharger <span lang="es">LNS Phonon TTS</span> (Google Drive)](https://drive.google.com/uc?id=1chjolo5icCJSr3jz30Eklq6issUXv6_4&export=download)
2. **Bibliothèques Visual C++ (paquet redistribuable requis sur certains systèmes) :** [Télécharger les bibliothèques Visual C++ (Google Drive)](https://drive.google.com/uc?id=18hnxc-Tcko2Ej3yHNsPddpaMjxCeaFyY&export=download)
3. **Tutoriel en audio et vidéo (téléchargement direct) :** [Télécharger le tutoriel audio/vidéo (Google Drive)](https://drive.google.com/uc?id=1v6voCfBbQKIn03-EnW-MINRDftc-sBj9&export=download)
4. **Plateforme de clonage vocal :** [Accéder à Gradium Studio](https://gradium.ai)

---

## Conseil d'installation important

> 💡 **Conseil pratique :** Évitez de placer le dossier dans des endroits protégés par Windows comme `C:\Program Files`. Mettez-le plutôt directement sur votre **Bureau** ou dans vos **Documents**.

---

## Sources et crédits

* **Source principale :** [<span lang="es">TecnoConocimiento Accesible</span>](https://blogspot.com)
* **Article original (en espagnol) :** [<span lang="es">LNS Phonon TTS: Conversor de texto a voz 100% local!</span>](https://tecnoconocimientoaccesible.blogspot.com/2026/12/lns-phonon-tts-conversor-de-texto-voz.html)