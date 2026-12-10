---
title: Présentation de Sonar Braille Printer - le logiciel gratuit de transcription et d'impression braille
permalink: "/presentation-sonar-braille-printer/"
layout: post
author: BlindHelp
---


<footer>Publié le Vendredi 27 Novembre 2026</footer>


# Présentation de Sonar Braille Printer

**Par Daniel SOUSA PAULO CASIMIRO**

Bonjour à toutes et à tous, chers amis !

Comme vous le savez aussi bien que moi, les logiciels de transcription et d’impression braille sont souvent très coûteux et, pour certains d’entre eux, il faut encore payer à chaque nouvelle mise à jour. C’est pour cette raison que j’ai décidé de créer mon propre logiciel : **Sonar Braille Printer**.

Étant moi-même aveugle et utilisateur du braille, je connais bien les difficultés que nous pouvons rencontrer au quotidien, notamment le coût des logiciels spécialisés et les problèmes de compatibilité avec certaines embosseuses, surtout les plus anciennes. Je me suis donc lancé dans cette belle aventure en développant un logiciel programmé en Python, avec la collaboration de deux assistants d’intelligence artificielle : **ChatGPT**, développé par OpenAI, et **Claude**, développé par Anthropic.

Et j’ai une bonne nouvelle pour vous : **Sonar Braille Printer est actuellement entièrement gratuit, y compris ses mises à jour !** Vous pouvez donc le télécharger, l’installer et profiter de ses fonctionnalités sans avoir à payer de licence. Mon objectif est avant tout de contribuer à notre autonomie et de rendre la transcription et l’impression braille accessibles au plus grand nombre, quels que soient les moyens financiers de chacun.

Grâce à cette collaboration, à mon expérience personnelle, à mes idées, aux nombreux essais et aux améliorations apportées au fil des versions, je suis aujourd’hui très heureux de vous présenter **Sonar Braille Printer dans sa version 2.2.2**.

Mais assez parlé de l’histoire de ce projet ! Je vous propose maintenant de découvrir ensemble les nombreuses fonctionnalités de Sonar Braille Printer.

---

## 1. Un logiciel conçu en pensant à nous, les utilisateurs du braille

Comme j’utilise moi-même quotidiennement le lecteur d’écran **NVDA**, l’accessibilité occupe une place essentielle dans le développement de ce logiciel. Voici quelques fonctionnalités concernant l’accessibilité :

* Navigation au clavier.
* Menus accessibles.
* Nombreux raccourcis clavier.
* Intégration du NVDA Controller Client.
* Annonces vocales pendant les opérations.
* Informations accessibles sur la progression des traitements.
* Annonces des erreurs et des opérations terminées.
* Prévisualisation accessible des documents braille.
* Possibilité d’activer ou de désactiver les annonces vocales supplémentaires.
* Transmission de messages vers un afficheur braille par l’intermédiaire de NVDA.

L’idée est que nous puissions préparer et imprimer nos documents de manière autonome, sans devoir systématiquement demander l’aide d’une personne voyante.

## 2. Une interface multilingue

Sonar Braille Printer dispose actuellement de ressources de traduction dans **90 langues**, parmi lesquelles :

* Le français, le luxembourgeois, l’allemand, le portugais, l’anglais, l’espagnol, l’italien, le néerlandais.
* Le serbe, le croate, le polonais, le roumain, le russe, l’ukrainien.
* L’arabe, le chinois, le japonais, le coréen, et bien d’autres encore !

J’aimerais que ce logiciel puisse être utilisé par des amis braillistes partout dans le monde, quelle que soit leur langue maternelle.

## 3. Plus de 250 tables de transcription braille

Pour la transcription, Sonar Braille Printer utilise le moteur **Liblouis 3.39**. Vous pouvez choisir parmi plus de 250 tables de transcription braille. Selon la langue et la table sélectionnées, vous pouvez travailler avec :

* Le braille intégral (également appelé braille non abrégé).
* Le braille abrégé.
* Le braille à six points et à huit points.
* Le braille informatique.
* Le braille anglais unifié (UEB).
* Différentes conventions nationales de transcription braille.

Vous pouvez également enregistrer vos tables préférées afin de les retrouver plus rapidement. Une fonction de **transcription inverse** permet aussi de convertir du braille en texte ordinaire, selon les possibilités de la table utilisée.

## 4. Une petite pensée particulière pour mes amis du Luxembourg !

Comme je vis moi-même au Luxembourg, il me tenait particulièrement à cœur d’intégrer le **braille luxembourgeois** dans Sonar Braille Printer. Le programme propose donc des tables de transcription luxembourgeoises à six et à huit points. Vous pouvez ainsi préparer et imprimer des menus, des lettres, des documents professionnels, des informations pratiques ou d’autres textes directement en luxembourgeois, tout en travaillant facilement en français, allemand, portugais et bien d'autres langues.

## 5. Ouvrez directement vos documents préférés !

Pas besoin de passer systématiquement par plusieurs logiciels ! Sonar Braille Printer prend en charge les formats suivants :

* **Texte & Web :** `TXT`, `TEXT`, `MD` (Markdown), `HTML`, `HTM`, `XHTML`.
* **Microsoft Word :** `DOCX`, `DOCM`, `DOTX`, ainsi que les anciens formats `DOC` et `DOT` (Word 6.0, Word 95 et Word 97–2003).
* **OpenOffice / LibreOffice & autres :** `ODT`, `OTT`, `RTF`.
* **Livres numériques & PDF :** `EPUB`, `PDF` (contenant du texte exploitable ; une OCR préalable reste nécessaire pour les PDF numérisés en images).
* **Formats Braille :** `BRF`, `BRL`, `PEF` (Portable Embosser Format).

> **Nouveauté v2.2.2 :** La lecture de ces formats est directement intégrée au logiciel. Vous n’avez plus besoin d’installer Microsoft Word, Apache OpenOffice ou LibreOffice simplement pour convertir vos documents avant leur transcription en braille.

## 6. Personnalisez entièrement la mise en page de vos documents braille

Pour s'adapter à toutes les embosseuses et tous les formats de papier, le logiciel intègre de nombreuses options de mise en page :

* Nombre de cellules braille par ligne et nombre de lignes par page.
* Marges supérieure, inférieure, gauche et droite (avec gestion de marges symétriques ou indépendantes pour le verso).
* Impression sur une seule face ou en recto verso.
* Retraits de paragraphes et présentation des titres.
* En-têtes, pieds de page, numérotation automatique, position et alignement des numéros de page.

*Exemple pratique :* Vous pouvez utiliser une marge gauche de trois cellules au recto et d’une cellule au verso. Le logiciel adapte la pagination en fonction de l’espace disponible sur chaque face, idéal pour relier vos documents ou les ranger dans des classeurs.

## 7. Création automatique d’une table des matières

Pour vos livres, manuels scolaires ou documents multi-chapitres, Sonar Braille Printer génère automatiquement une table des matières comprenant :

* La détection des titres et la génération des entrées.
* L’insertion des points de conduite.
* L’indication des numéros réels des pages braille et la gestion de la pagination.
* Le début du corps du document sur une page recto.

## 8. Division automatique des documents en plusieurs volumes

Un livre imprimé en braille prenant rapidement de la place, Sonar Braille Printer permet de diviser automatiquement les documents volumineux en plusieurs volumes selon le nombre de feuilles souhaité. Le programme privilégie une séparation avant le début d’un nouveau chapitre et peut générer des pages de titre (ex. : *Volume 1 sur 3*). Vous pouvez ensuite imprimer un volume spécifique ou l’ensemble.

## 9. Vous avez une ancienne embosseuse braille ? Ne la mettez pas encore à la retraite !

Sonar Braille Printer dispose actuellement d’un catalogue de **52 profils d’embosseuses et de familles de modèles**, parmi lesquels :

* **Index Braille :** Index Basic, Basic-D, Basic-S, Everest (premières générations), Everest-D V3, V4, V5, BrailleBox, FanFold-D, 4X4 PRO, 4Waves PRO, Braille & Print.
* **Braillo :** Braillo 200, 270, 300, 400, 440, 600, 650, 1000.
* **ViewPlus :** Tiger Max, Columbia, Delta, Premier, EmPrint SpotDot, EmFuse, Tiger Pro, Tiger Cub, Tiger Elite.
* **Autres fabricants et modèles :** Enabling Technologies, Romeo, Juliet, Trident, BookMaker, Braille Express, APH PixBlaster, Braille Blazer, Thiel, Harpo Mountbatten, Interpoint, Cidat, Telesensory VersaPoint, ainsi qu'un **profil générique BRF**.

*Note : Toutes les embosseuses répertoriées n’ayant pas encore été testées physiquement, vos retours d’expérience sont les bienvenus !*

## 10. Détection automatique de votre embosseuse

Sonar Braille Printer peut analyser les informations disponibles dans Windows (nom de l’imprimante, pilote installé, port de connexion, informations Plug and Play). Pour certains anciens modèles, il peut même vous demander de saisir le message vocal prononcé par l’embosseuse à la mise sous tension afin d'identifier le modèle. La sélection manuelle reste bien entendu disponible.

## 11. Une attention particulière aux anciennes Index Everest

Les anciennes embosseuses Index Everest (notamment d'avant 2004) utilisent des commandes spécifiques. Sonar Braille Printer intègre des protocoles dédiés permettant d'envoyer des commandes temporaires (simple face ou recto verso) sans altérer durablement les configurations A, B ou C enregistrées dans l'appareil. Les modèles Everest-D V3, V4 et V5 bénéficient également de commandes adaptées.

## 12. Plusieurs possibilités de connexion

Selon votre matériel, vous pouvez imprimer via :

* La file d’impression de Windows.
* Une connexion réseau TCP/IP.
* Une connexion USB.
* Un port parallèle LPT ou un port série COM.
* La création d’un fichier contenant les données d’impression.

Vous pouvez également définir les pages à imprimer, le nombre de copies et le mode d’impression.

## 13. Vérifiez vos documents avant de gaspiller du papier !

Avant de lancer une impression, profitez d'une **prévisualisation accessible** permettant de consulter :

* Le contenu des pages braille et la numérotation.
* La distinction entre le recto et le verso.
* La disposition du texte, le nombre total de pages et le nombre de feuilles nécessaires.
Un test d’alignement sur deux pages est également inclus.

## 14. Écrivez directement en braille avec votre clavier !

À la manière d'une machine Perkins, saisissez directement du braille depuis un clavier classique en activant le mode dédié avec le raccourci Ctrl+K :

* Points braille : F (point 1), D (point 2), S (point 3), J (point 4), K (point 5), L (point 6), ainsi que deux touches supplémentaires pour les points 7 et 8.
* NVDA peut annoncer les points saisis, faisant de cet outil un excellent support pour l'apprentissage ou la création d'exercices.

## 15. Imprimez plusieurs documents en une seule opération

Sélectionnez plusieurs documents pour les imprimer à la chaîne ou les exporter en lot au format BRF. Le logiciel annonce l'avancement (ex. : « Fichier 2 sur 10 ») et poursuit le traitement des fichiers suivants même si l'un d'eux rencontre une erreur.

## 16. Enregistrez vos réglages préférés

Créez plusieurs profils personnalisés mémorisant :

* Le modèle de votre embosseuse et le type de connexion.
* Votre table de transcription braille.
* Le nombre de cellules par ligne, de lignes par page et les différentes marges.
* Le mode d’impression.

Accédez instantanément aux neuf premiers profils via les raccourcis Ctrl+Maj+1 à Ctrl+Maj+9.

## 17. Partagez vos documents braille avec vos amis

Exportez et conservez vos travaux aux formats BRF (Braille Ready Format) et PEF (Portable Embosser Format) pour les partager facilement avec vos proches, des associations ou des centres de transcription.

## 18. Configuration requise et technologies utilisées

* Systèmes d'exploitation : Windows 10 (64 bits) et Windows 11 (64 bits).
* Technologies : Python 3.15, wxPython (interface), Liblouis 3.39 (transcription), NVDA Controller Client (accessibilité), PyInstaller et Inno Setup.
* Documentation : Manuel disponible en portugais et en anglais (proposé par défaut pour les autres langues).

## 19. Les nouveautés de la version 2.2.2

* Lecture directe des formats de documents pris en charge sans suite bureautique externe.
* Meilleure compatibilité avec les anciens documents Word et prise en charge de certains fichiers enregistrés en mode rapide.
* Amélioration du processus de compilation, réduction des blocages et ajout d'annonces vocales lors des traitements prolongés.

## 20. Un logiciel créé par un ami brailliste, pour ses amis braillistes

Mes chers amis, ce projet me tient vraiment à cœur. L’intelligence artificielle m’a permis de concrétiser mes idées, tandis que mon expérience personnelle en tant qu’utilisateur aveugle et brailliste guide les choix et les fonctionnalités du programme.
J’aimerais que cette aventure devienne collective ! Vos suggestions, vos idées, vos expériences et vos remarques contribueront à l’amélioration des prochaines versions. N’hésitez pas à me contacter pour signaler un problème, proposer une fonctionnalité ou partager votre retour d'expérience.

## 21. Télécharger Sonar Braille Printer 2.2.2

* Nom du logiciel : Sonar Braille Printer
* Version : 2.2.2
* Développeur : Daniel SonarCode (Daniel SOUSA PAULO CASIMIRO)
* Langage & Collaboration : Python, développé avec ChatGPT et Claude
* Systèmes : Windows 10 et Windows 11 (64 bits)
* Capacités : 90 langues d'interface | +250 tables braille | 52 profils d'embosseuses
* 👉 [Accéder à la page de téléchargement (Google Drive)](https://drive.google.com/file/d/1Fn-6yDwZplS1bpiv28zhEQDia1TcweFM/view?pli=1)
* 👉 [Téléchargement direct du programme d'installation](https://drive.usercontent.google.com/download?id=1Fn-6yDwZplS1bpiv28zhEQDia1TcweFM&export=download&authuser=0&confirm=t)

## ⚠️ Avertissement concernant les liens de téléchargement

> **Information importante :** Les liens habituels pour télécharger **Sonar Braille Printer** ne sont malheureusement plus valides pour le moment :
> * 👉 [Accéder à la page de téléchargement (Google Drive)](https://drive.google.com/file/d/1Fn-6yDwZplS1bpiv28zhEQDia1TcweFM/view?pli=1)
> * 👉 [Téléchargement direct du programme d'installation](https://drive.usercontent.google.com/download?id=1Fn-6yDwZplS1bpiv28zhEQDia1TcweFM&export=download&authuser=0&confirm=t)
> 
> Nous suivons la situation de près et mettrons cet article à jour dès que de nouveaux liens fonctionnels seront disponibles.

### Question concernant Sonar Braille Printer

En attendant le rétablissement des téléchargements, ou si vous avez une question spécifique à propos de cet outil, vous pouvez joindre directement son créateur par e-mail :

[Contacter l'auteur de Sonar Braille Printer : Daniel SOUSA PAULO CASIMIRO](mailto:dj_daniel_sousa@outlook.pt?subject=Question%20concernant%20Sonar%20Braille%20Printer)

# Remerciements

Un immense merci à Daniel SOUSA PAULO CASIMIRO (Daniel SonarCode) pour le partage généreux de cette présentation détaillée, mais surtout pour son engagement remarquable en faveur de l'accessibilité numérique et de l'autonomie des personnes aveugles et malvoyantes. Merci d'offrir gratuitement à la communauté francophone et internationale un outil aussi complet, pensé par et pour les utilisateurs du braille !

« Sonar Braille Printer — Le braille sans frontières ! La technologie au service de notre autonomie ! »