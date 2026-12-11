---
title: Phonon for NVDA  - 102 voix neurales hors ligne et ultra-rapides pour votre lecteur d'écran
permalink: "/phonon-for-nvda-extension-synthese-vocale-hors-ligne/"
layout: post
author: BlindHelp
---


<footer>Publié le Lundi 7 Décembre 2026</footer>


# Phonon for NVDA : 102 voix neurales hors ligne et ultra-rapides pour votre lecteur d'écran

Développée par **Andre Louis** (*OnjLouis*), l'extension **Phonon for NVDA** intègre nativement le moteur de synthèse vocale open-source **Phonon** (créé par Gradium) directement dans le lecteur d'écran NVDA. 

Contrairement aux solutions nécessitant une connexion Internet ou un serveur externe en arrière-plan, cette extension fonctionne **100 % hors ligne** et inclut directement le modèle vocal ainsi que ses **102 voix** dès l'installation.

Un grand merci à **Andre Louis** pour ce développement majeur qui offre aux utilisateurs de lecteurs d'écran une réactivité remarquable et des voix naturelles sans latence.

---

## Caractéristiques principales de l'extension

* **100 % autonome et hors ligne :** Le modèle linguistique et les 102 voix sont intégrés dans le paquet d'installation ; aucun serveur ni clé API n'est requis.
* **Multilingue (5 langues) :** Prend en charge le **français**, l'**anglais**, l'**espagnol**, l'**allemand** et le **portugais**, avec une option de filtrage par langue dans les paramètres.
* **Accélération matérielle Vulkan (GPU) :** Activée par défaut, elle permet de générer la parole via votre carte graphique (même intégrée) afin de garantir une réactivité quasi instantanée sans ralentir le processeur. Si aucun GPU compatible n'est disponible, l'extension bascule automatiquement et silencieusement sur le processeur (CPU).
* **Contrôles NVDA complets :** Prend en charge la sortie audio standard de NVDA, le réglage de la vitesse, l'augmentation de débit (*Rate boost*), la hauteur (ton) et le volume.
* **Gestion intelligente du cache :** Un système de mise en cache des voix réduit le temps de chargement lorsque vous basculez fréquemment d'une voix à une autre.
* **Mises à jour signées :** L'extension intègre un mécanisme de vérification et de mise à jour sécurisée.

---

## Configuration requise

Pour installer et utiliser **Phonon for NVDA**, votre système doit répondre aux critères suivants :
* **Lecteur d'écran :** NVDA **2026.2 ou ultérieur** (architecture **64 bits**).
* **Système d'exploitation :** Windows 10 ou Windows 11 (64 bits).
* **Processeur :** Processeur compatible avec les instructions **AVX2** (standard sur la majorité des PC produits depuis 2013).

---

## Guide d'installation pas à pas (pour débutants)

Si vous n'avez jamais installé d'extension (fichier `.nvda-addon`) dans NVDA, suivez ces étapes très simples :

1. **Téléchargez l'extension :** Récupérez le fichier portant l'extension `.nvda-addon` depuis la page des versions (*Releases*) du dépôt GitHub d'Andre Louis ou depuis sa page officielle.
2. **Lancez l'installation :** Ouvrez votre dossier **Téléchargements** et appuyez sur la touche **Entrée** sur le fichier `.nvda-addon` que vous venez de télécharger.
3. **Confirmez l'ajout :** Une boîte de dialogue de NVDA s'ouvre pour vous demander si vous souhaitez vraiment installer cette extension. Appuyez sur **Oui** (ou faites `Alt + O`).
4. **Redémarrez NVDA :** Une fois l'installation terminée, NVDA vous propose de redémarrer immédiatement pour appliquer les changements. Validez en appuyant sur **Oui**.
5. **Sélectionnez le synthétiseur Phonon :**
   * Après le redémarrage de NVDA, appuyez sur **`NVDA + Ctrl + S`** (où `NVDA` correspond généralement à la touche `Inser` ou `Verr. Maj`) pour ouvrir la fenêtre **Sélectionner un synthétiseur**.
   * À l'aide des flèches haut/bas, choisissez **Phonon** dans la liste, puis appuyez sur **Entrée**.
6. **Choisissez votre voix :** Ouvrez les paramètres de la parole avec **`NVDA + Ctrl + V`** pour sélectionner l'une des 102 voix incluses (vous pouvez filtrer par langue, par exemple le français) et ajuster le débit ou la hauteur selon vos préférences.

---

## Utilisation des voix clonées (`.safetensors`) avec NVDA

L'un des grands atouts de l'écosystème Phonon est sa compatibilité avec les empreintes vocales personnalisées au format `.safetensors` :
* Vous pouvez créer votre propre voix ou en concevoir une sur mesure via [Gradium Studio](https://gradium.ai) (à partir d'un échantillon vocal d'environ 11 secondes).
* Il est également possible d'explorer le catalogue officiel sur [Hugging Face (gradium/phonon-voices)](https://huggingface.co/gradium/phonon-voices) pour récupérer des modèles vocaux supplémentaires.
* Les voix personnalisées créées avec l'outil autonome <span lang="es">LNS Phonon TTS</span> de Libardo Nova partagent le même format et sont conçues pour être exploitées dans cet environnement.

---

## Astuces d'utilisation et ressources complémentaires

* **Vérifier le moteur actif (GPU ou CPU) :** Dans les paramètres de Phonon au sein de NVDA, vous pouvez vérifier si la synthèse utilise actuellement l'accélération **GPU (Vulkan)** ou le **CPU**.
* **Changement automatique de langue :** Si vous lisez régulièrement des documents bilingues (par exemple français et espagnol ou anglais), combinez cette extension avec le module complémentaire **Auto TTS for NVDA** pour basculer automatiquement d'une voix Phonon à une autre selon la langue détectée.
* **Exportation de textes en audio :** **Phonon for NVDA** est entièrement compatible avec l'extension **soundWave** (du même auteur), qui permet de convertir des fichiers texte ou le contenu du presse-papiers en fichiers audio `.wav`, `.mp3` ou `.flac`.
* **Utiliser Phonon dans d'autres logiciels Windows :** Andre Louis propose également **Phonon SAPI**, une version dédiée permettant d'utiliser ces mêmes 102 voix dans n'importe quelle application Windows compatible SAPI 5 (comme JAWS, Balabolka, etc.).

---

## Téléchargements et liens officiels

* **Page officielle des projets d'Andre Louis :** [Consulter OnjLouis Projects (section Phonon)](https://github.com/OnjLouis)
* **Code source et versions (Releases) sur GitHub :** [Dépôt GitHub OnjLouis / phononNVDA](https://github.com/OnjLouis/phononNVDA)
* **Catalogue officiel des voix (Hugging Face) :** [Dépôt gradium/phonon-voices](https://huggingface.co/gradium/phonon-voices)
* **Studio de clonage vocal :** [Accéder à Gradium Studio](https://gradium.ai)
* **Article lié sur ce blog :** [Découvrir le convertisseur portable <span lang="es">LNS Phonon TTS</span>](https://blindhelp.github.io/lns-phonon-tts-convertisseur-texte-parole-local/)