---
title: Google TTS pour NVDA
permalink: "/google-tts-pour-nvda/"
layout: post
author: BlindHelp
---


<footer>Publié le Mercredi 21 Octobre 2026</footer>


# Google TTS pour NVDA

**Auteurs :** Nguyen Anh Duc, Dao Duc Trung et Pham Hung Vuong

**Avis d'indépendance :** Google TTS pour NVDA est un projet d'accessibilité indépendant et open-source. Il n'est ni affilié, ni sponsorisé, ni approuvé par Google LLC. Google est une marque déposée de Google LLC.

Depuis longtemps, les utilisateurs de lecteurs d'écran souhaitent pouvoir utiliser les voix familières de la technologie de synthèse vocale de Google sur NVDA pour Windows, à l'instar de l'expérience offerte par les lecteurs d'écran sur Android.

**Google TTS pour NVDA** a été créé pour réaliser ce souhait. En exploitant la technologie de synthèse vocale de Google via WebAssembly (WASM), exécutée en arrière-plan dans un environnement d'exécution de navigateur Chromium pris en charge tel que Google Chrome, Microsoft Edge ou Brave, cette extension apporte des voix Google naturelles et familières pour améliorer votre utilisation quotidienne de l'ordinateur.

Une fois les paquets vocaux souhaités téléchargés, l'extension fonctionne entièrement hors ligne sur votre ordinateur, offrant une synthèse vocale réactive sans nécessiter de connexion Internet permanente.

## Sommaire

* [Fonctionnalités principales](#fonctionnalités-principales)
* [Configuration requise](#configuration-requise)
* [Installation de l'extension](#installation-de-lextension)
* [Désinstallation de l'extension](#désinstallation-de-lextension)
* [Guide de démarrage rapide](#guide-de-démarrage-rapide)
* [Gestion des voix](#gestion-des-voix)
* [Configuration](#configuration)
  * [Paramètres de la parole](#paramètres-de-la-parole)
  * [Paramètres de l'extension](#paramètres-de-lextension)
  * [Mises à jour de l'extension](#mises-à-jour-de-lextension)
  * [Profils de langue automatiques](#profils-de-langue-automatiques)
* [Résolution du silence de l'environnement d'exécution Edge](#résolution-du-silence-de-lenvironnement-dexécution-edge)
* [Remarques](#remarques)
* [Contributions de la communauté](#contributions-de-la-communauté)
* [Assistance et contact](#assistance-et-contact)

## Fonctionnalités principales

* **Fonctionnement entièrement hors ligne :** La parole est traitée localement une fois les paquets vocaux nécessaires téléchargés.
* **Langues et voix variées :** Propose plusieurs paquets vocaux Google TTS pour les langues prises en charge.
* **Réponse rapide et faible latence :** Utilise la segmentation de texte et la mise en mémoire tampon audio pour améliorer la réactivité de NVDA.
* **Gestionnaire de voix Google TTS :** Parcourez, téléchargez, supprimez et inspectez les paquets vocaux depuis une boîte de dialogue accessible.
* **Sélection de l'environnement d'exécution Chromium :** Choisissez Google Chrome, Microsoft Edge ou Brave comme navigateur d'arrière-plan pris en charge.
* **Profils de langue automatiques :** Utilisez éventuellement des profils par langue afin que chaque langue dispose de ses propres paramètres de voix et de parole.
* **Mises à jour intégrées de l'extension :** Recherchez les mises à jour de l'extension depuis les paramètres de NVDA, avec une vérification automatique facultative à chaque démarrage.

## Configuration requise

* **NVDA :** Version 2024.1 ou ultérieure. L'extension prend en charge les versions 2024 à 2026 de NVDA sur les architectures 32 bits (x86) et 64 bits (x64).
* **Navigateur Chromium :** Google Chrome, Microsoft Edge ou Brave installé sur votre ordinateur. Si vous utilisez Microsoft Edge comme environnement d'exécution, le runtime Microsoft Edge WebView2 doit également être disponible.
* **Session utilisateur Windows interactive :** Ne comptez pas sur cette extension là où l'environnement d'exécution du navigateur Chromium ne peut pas démarrer, comme l'écran de connexion Windows, les bureaux sécurisés, Windows PE, les environnements de récupération ou d'autres sessions Windows minimales.

## Installation de l'extension

Pour installer manuellement l'extension à partir d'un fichier `.nvda-addon` :

1. Téléchargez le fichier d'extension `googleTTSForNVDA-x.x.nvda-addon` sur votre ordinateur.
2. **Méthode directe :** Ouvrez l'Explorateur de fichiers Windows, localisez le fichier `.nvda-addon` téléchargé et appuyez sur `Entrée` (ou double-cliquez dessus).
3. **Méthode via le Gestionnaire d'extensions :** Vous pouvez également ouvrir le **Menu NVDA → Outils → Gestionnaire d'extensions**, cliquer sur le bouton **Installer...**, puis sélectionner le fichier `.nvda-addon` sur votre ordinateur.
4. Dans la boîte de dialogue de confirmation de NVDA, sélectionnez **Oui** pour confirmer que vous souhaitez installer l'extension.
5. Une fois l'installation terminée, NVDA vous invitera à redémarrer pour appliquer les changements. Cliquez sur **Oui** pour redémarrer NVDA immédiatement.

## Désinstallation de l'extension

Pour supprimer Google TTS pour NVDA de votre ordinateur :

1. Si Google TTS est actuellement votre synthétiseur actif, appuyez sur `NVDA+Ctrl+S` et basculez d'abord vers un autre synthétiseur (par exemple **eSpeak NG** ou **Windows OneCore**).
2. Ouvrez le **Menu NVDA → Outils → Gestionnaire d'extensions**.
3. Dans l'onglet **Extensions installées**, sélectionnez **Google TTS For NVDA** dans la liste.
4. Cliquez sur le bouton **Supprimer**, puis confirmez en sélectionnant **Oui**.
5. Cliquez sur **Fermer**, puis acceptez le redémarrage de NVDA pour finaliser la suppression de l'extension.

## Guide de démarrage rapide

1. Ouvrez la boîte de dialogue **Sélectionner un synthétiseur** de NVDA en appuyant sur `NVDA+Ctrl+S` et choisissez **Google TTS For NVDA**.
2. Si aucun paquet vocal n'est installé, NVDA affichera un message indiquant qu'aucune voix Google TTS pour NVDA n'est installée. Appuyez sur **OK** pour ouvrir le Gestionnaire de voix Google TTS et télécharger un paquet vocal. Appuyez sur **Annuler** pour continuer à utiliser votre synthétiseur actuel pour le moment.
3. Dans le Gestionnaire de voix Google TTS, téléchargez au moins un paquet vocal depuis l'onglet **Télécharger**.
4. Une fois le téléchargement terminé, ouvrez les **Paramètres de la parole** (`NVDA+Ctrl+V`) pour sélectionner votre langue et votre variante préférées.

## Gestion des voix

Vous pouvez ouvrir le Gestionnaire de voix Google TTS à tout moment pour ajouter ou supprimer des paquets vocaux :

* Appuyez sur le raccourci `NVDA+Ctrl+Maj+G`, ou
* Allez dans **Menu NVDA → Outils → Gestionnaire de voix Google TTS...**

Le Gestionnaire de voix Google TTS comporte deux onglets :

* **Installées :** Affiche les paquets vocaux déjà stockés sur votre ordinateur. La colonne **État** vous indique si chaque paquet est **Utilisable**, non pris en charge par le moteur intégré, s'il lui manque un paquet requis, s'il est requis par un autre paquet installé ou s'il dépend d'un autre paquet.
* **Télécharger :** Affiche les paquets pouvant être téléchargés. La colonne **État** explique si un paquet est disponible au téléchargement, s'il nécessite un autre paquet, si son paquet requis est déjà installé ou s'il est requis par d'autres paquets téléchargeables.

Dans chaque onglet, les contrôles apparaissent dans cet ordre : **Filtrer par langue**, **Cocher tous les paquets vocaux**, la liste des paquets, puis **Supprimer les paquets vocaux cochés** ou **Télécharger les paquets vocaux cochés**. La boîte de dialogue comporte également une ligne d'**État** ainsi que les boutons **Actualiser**, **Ouvrir le dossier des paquets vocaux** et **Fermer**.

Pour ajouter des voix, utilisez l'onglet **Télécharger**, cochez les paquets souhaités et appuyez sur **Télécharger les paquets vocaux cochés**. Pour supprimer des voix, utilisez l'onglet **Installées**, cochez les paquets dont vous ne voulez plus et appuyez sur **Supprimer les paquets vocaux cochés**.

Certains paquets vocaux dépendent d'un autre paquet. Lorsque vous téléchargez un paquet dépendant, le Gestionnaire de voix peut également télécharger le paquet requis. Lorsque vous supprimez un paquet dont dépendent d'autres paquets installés, le Gestionnaire de voix inclut ces paquets dépendants afin de ne pas laisser de voix inutilisables.

Le Gestionnaire de voix vous empêche de supprimer accidentellement le dernier paquet vocal utilisable. Si Google TTS pour NVDA n'est pas le synthétiseur actuel, l'avertissement est positionné par défaut sur **Non**. Si Google TTS pour NVDA est le synthétiseur actuel, le Gestionnaire de voix vous demande de passer d'abord à un autre synthétiseur et conserve le dernier paquet utilisable installé si vous ne changez pas de synthétiseur.

Vous pouvez utiliser la liste déroulante **Filtrer par langue** dans l'un ou l'autre onglet pour afficher uniquement les paquets vocaux de la langue souhaitée (par exemple, anglais ou vietnamien) afin de trouver des voix plus rapidement. De plus, vous pouvez cliquer sur **Ouvrir le dossier des paquets vocaux** si vous souhaitez vérifier où les paquets vocaux sont stockés sur votre ordinateur.

Les téléchargements et suppressions de voix sont gérés en arrière-plan afin que vous puissiez continuer à utiliser NVDA sans interruption. Les annonces de progression se limitent aux étapes importantes et aux résultats finaux afin de ne pas répéter chaque petit changement de pourcentage.

## Configuration

### Paramètres de la parole

La boîte de dialogue des paramètres de la parole de NVDA (`NVDA+Ctrl+V`) propose l'option **Pauses** pour Google TTS pour NVDA, que les profils de langue automatiques soient activés ou désactivés. Lorsque les profils de langue automatiques sont désactivés, la boîte de dialogue propose également :

* **Voix :** Choisissez la langue Google TTS installée.
* **Variante :** Choisissez le nom de la voix dans cette langue, y compris les voix Chrome OS et Google Natural lorsqu'elles sont installées.
* **Débit :** Ajustez la vitesse de lecture.
* **Augmentation du débit :** Activez cette option pour doubler la vitesse d'élocution pour une lecture très rapide.
* **Hauteur :** Ajustez la hauteur (tonalité) de la voix.
* **Volume :** Ajustez le volume de la parole.

**Pauses :** Choisissez si les pauses restent inchangées, sont raccourcies uniquement à la fin du texte ou sont raccourcies tout au long de la parole pour une lecture plus rapide. Ce paramètre s'applique à toute la synthèse vocale Google TTS.

### Paramètres de l'extension

Sous **Menu NVDA → Préférences → Paramètres → Google TTS For NVDA**, vous pouvez configurer :

* **Environnement d'exécution du navigateur Chromium :** Choisissez Google Chrome, Microsoft Edge ou Brave comme environnement d'exécution Chromium en arrière-plan pour l'extension. Le panneau des paramètres affiche la disponibilité du navigateur.
* **État de l'environnement d'exécution Chromium :** Vérifiez l'environnement sélectionné, la disponibilité du navigateur et l'environnement de secours actif lorsqu'un tel environnement est utilisé.
* **Garder l'environnement d'exécution Google TTS prêt en arrière-plan :** Activez cette option pour permettre à Google TTS de préparer l'environnement du navigateur et le paquet vocal actuel pendant qu'un autre synthétiseur est actif, afin que le retour à Google TTS soit plus rapide. Ce paramètre est désactivé par défaut. Une fois activé et après avoir appuyé sur OK ou Appliquer, il peut utiliser plus de mémoire et garder des fichiers d'exécution ouverts jusqu'à ce que vous le désactiviez ou quittiez NVDA.
* **État de l'environnement d'exécution en arrière-plan :** Vérifiez si ce paramètre est désactivé, inutile parce que Google TTS est déjà le synthétiseur actuel, ou en attente de démarrage après avoir appuyé sur OK ou Appliquer.
* **Utiliser les profils de langue automatiques :** Active la sélection automatique de profil et ouvre les contrôles de profil décrits ci-dessous.
  * **Langue du profil préféré :** Choisissez la langue de profil activée utilisée lorsqu'une phrase n'est pas claire. Cette liste peut être vide tant qu'au moins un profil de langue n'est pas activé.
  * **Profil de langue automatique :** Choisissez le profil de langue installé à modifier.
  * **Utiliser ce profil de langue :** Active le profil de langue sélectionné.
  * **Variante, Débit, Augmentation du débit, Hauteur, Volume, Pourcentage de changement de hauteur pour les majuscules, Dire « maj » avant les majuscules, Bipper pour les majuscules, Utiliser la fonctionnalité d'épellation si prise en charge :** Configurez les valeurs vocales pour le profil activé sélectionné.
  * **État des profils de langue automatiques :** Vérifiez si les profils sont désactivés, indisponibles, s'il manque un profil sélectionné ou s'ils sont actifs.
* **Mises à jour :** Contient les contrôles de mise à jour de l'extension ci-dessous.
  * **Rechercher automatiquement les mises à jour de l'extension au démarrage de NVDA :** Permet à Google TTS pour NVDA de vérifier une fois après le prochain démarrage de NVDA. Désactivé par défaut.
  * **État de mise à jour de l'extension :** Vérifiez la version installée de l'extension, si les vérifications automatiques au démarrage sont activées ou désactivées, et si une vérification est actuellement en cours.
  * **Rechercher des mises à jour... :** Recherche manuellement la dernière version stable de l'extension.

La catégorie de paramètres Google TTS pour NVDA peut également être ouverte à l'aide d'un geste de commande personnalisé. Aucun raccourci n'est attribué par défaut ; attribuez-en un depuis **Menu NVDA → Préférences → Gestes de commandes** sous la catégorie **Google TTS For NVDA**.

### Mises à jour de l'extension

Ouvrez **Menu NVDA → Préférences → Paramètres → Google TTS For NVDA** et appuyez sur **Rechercher des mises à jour...** pour vérifier la dernière version stable. Les vérifications manuelles affichent une boîte de dialogue OK lorsque l'extension est déjà à jour, lorsque la connexion Internet est inaccessible ou lorsque la réponse de mise à jour ne peut pas être comprise.

Lorsqu'une nouvelle version est disponible, Google TTS pour NVDA affiche une boîte de dialogue **Informations sur la mise à jour** indiquant la taille du téléchargement, la version minimale de NVDA, la dernière version de NVDA testée et le journal des modifications. Choisissez **Oui** pour télécharger le paquet `.nvda-addon` dans NVDA. Pendant le téléchargement, la boîte de dialogue **Téléchargement de la mise à jour de Google TTS For NVDA** affiche l'**État du téléchargement**, une barre de progression lorsque la taille est connue, et **Annuler**. L'extension vérifie le fichier téléchargé par rapport à la taille et à la somme de contrôle SHA256 du manifeste de mise à jour, puis ouvre le programme d'installation d'extensions normal de NVDA.

Les vérifications automatiques au démarrage sont désactivées par défaut. Si vous les activez, Google TTS pour NVDA effectue une vérification unique après le prochain démarrage de NVDA et reste silencieux sauf si une nouvelle version est disponible. La vérification manuelle reste disponible, que les vérifications automatiques soient activées ou non. Si une vérification de démarrage en arrière-plan est déjà en cours lorsque la catégorie des paramètres est ouverte, le bouton de vérification manuelle est désactivé jusqu'à la fin de cette vérification. La modification de la case à cocher **Rechercher automatiquement les mises à jour de l'extension au démarrage de NVDA** affecte les futurs démarrages de NVDA et n'interrompt pas une vérification déjà en cours.

L'outil de mise à jour peut également reconnaître de petits correctifs (hotfixes) au sein d'une même version publique. Cela permet aux mainteneurs de publier des correctifs de compatibilité ou de fiabilité sans modifier le numéro de version affiché, tandis que NVDA peut toujours proposer la version la plus récente lorsque les métadonnées de publication indiquent qu'elle est disponible.

### Profils de langue automatiques

Lorsque l'option **Utiliser les profils de langue automatiques** est activée, les phrases détectées utilisent les profils par langue de l'extension au lieu des paramètres de la parole normaux de NVDA. Si un seul profil de langue est activé, ce profil est utilisé pour chaque phrase. Vos paramètres habituels de langue et de variante Google TTS redeviennent disponibles lorsque les profils de langue automatiques sont désactivés.

Les profils de langue automatiques utilisent les bibliothèques de détection CLD2 intégrées pour les versions 32 bits (x86) et 64 bits (x64) de NVDA. Les résultats CLD2 ne sont acceptés que lorsqu'ils sont suffisamment fiables pour l'une des langues activées. Si le texte est trop court ou ambigu, l'extension utilise des signaux linguistiques locaux prudents lorsqu'ils sont disponibles, puis se rabat sur la langue activée préférée.

1. Ouvrez **Menu NVDA → Préférences → Paramètres → Google TTS For NVDA**.
2. Activez **Utiliser les profils de langue automatiques**.
3. Allez sur **Langue du profil préféré**. Seules les langues activées apparaissent dans cette liste ; elle peut donc être vide tant que vous n'avez pas activé de profil.
4. Sélectionnez un **Profil de langue automatique**.
5. Cochez la case **Utiliser ce profil de langue** pour chaque langue que vous souhaitez que les profils de langue automatiques utilisent. Les profils de langue sont désactivés tant que cette case n'est pas cochée.
6. Pour chaque langue activée, définissez **Variante**, **Débit**, **Augmentation du débit**, **Hauteur**, **Volume**, **Pourcentage de changement de hauteur pour les majuscules**, **Dire « maj » avant les majuscules**, **Bipper pour les majuscules** et **Utiliser la fonctionnalité d'épellation si prise en charge**.
7. Revenez à **Langue du profil préféré** et choisissez la langue activée utilisée lorsqu'une phrase n'est pas claire.

Le débit, la hauteur et le volume utilisent des curseurs comme dans les paramètres de la parole de NVDA. La hauteur des majuscules utilise un champ d'édition numérique afin que vous puissiez l'ajuster avec précision.

Les paramètres globaux de NVDA tels que le niveau de ponctuation et de symboles, le changement automatique de dialecte, l'annonce des changements de langue, la normalisation Unicode, les données du Consortium Unicode (y compris les émojis), les dictionnaires de symboles supplémentaires, les descriptions différées de caractères et les choix de mode de parole restent dans les paramètres de la parole de NVDA.

Google TTS ignore les commandes de changement automatique de langue et de dialecte propres à NVDA pour ce synthétiseur, de sorte que ces options globales ne forcent pas Google TTS à changer de voix. Utilisez les profils de langue automatiques de Google TTS lorsque vous souhaitez une sélection automatique de voix/profil dans cette extension. Si l'option **Signaler les changements de langue lors de la lecture** de NVDA est activée, les noms de langues annoncés suivent la détection automatique des profils de langue de Google TTS lorsque les profils sont activés. Lorsque les profils sont désactivés, NVDA peut toujours utiliser les changements de langue fournis par l'application pour le signalement des langues et le traitement des caractères/symboles, y compris les dictionnaires de ponctuation et de symboles, mais Google TTS ne changera pas de voix suite à ces commandes.

Les profils de langue automatiques définissent le contexte linguistique avant que NVDA ne traite le texte, de sorte que la prononciation des symboles et le traitement des dictionnaires de parole de NVDA restent dans le flux vocal normal pour le contexte linguistique sélectionné.

Lorsque les profils de langue automatiques sont désactivés, les dictionnaires vocaux de NVDA fonctionnent normalement pour la variante Google TTS actuellement sélectionnée. Lorsqu'ils sont activés, l'extension utilise temporairement le dictionnaire vocal de la variante sélectionnée pour chaque profil de langue activé pendant que NVDA traite ce segment. Les dictionnaires par défaut et temporaires de NVDA suivent toujours le comportement normal de NVDA.

Lorsque les profils de langue automatiques sont activés, la boîte de dialogue des paramètres de la parole de NVDA ne propose pas les contrôles normaux de voix, variante, débit, augmentation du débit, hauteur et volume pour ce synthétiseur. Elle affiche un avis focalisable vous dirigeant vers la catégorie de paramètres Google TTS pour NVDA. L'option **Pauses** reste disponible dans les paramètres de la parole et s'applique à toute la parole Google TTS. Les commandes habituelles de l'anneau des paramètres du synthétiseur, telles que `NVDA+Ctrl+Flèches` sur les claviers de bureau ou `NVDA+Maj+Ctrl+Flèches` sur les claviers d'ordinateurs portables, annoncent cet avis au lieu de modifier la voix ou les valeurs vocales de Google TTS dans ce mode. Google TTS utilise également les options de majuscules et d'épellation de chaque profil activé lorsque les profils de langue automatiques sont activés ; les valeurs normales des paramètres de la parole redeviennent disponibles lorsqu'ils sont désactivés. Les messages d'état dans la catégorie de paramètres Google TTS pour NVDA sont également accessibles avec la touche Tab afin que les lecteurs d'écran puissent les annoncer.

## Résolution du silence de l'environnement d'exécution Edge

Si vous choisissez **Microsoft Edge** comme environnement d'exécution Chromium, Google TTS pour NVDA vérifie également si le runtime Microsoft Edge WebView2 est disponible. Edge peut être installé alors que WebView2 est manquant ou endommagé ; dans ce cas, l'extension ne peut pas utiliser Edge pour la synthèse vocale. Google Chrome et Brave ne dépendent pas de WebView2.

WebView2 est l'environnement d'exécution Microsoft Edge utilisé par les applications Windows natives pour héberger du contenu Web. Il est lié à Microsoft Edge, mais la présence du navigateur Edge classique ne signifie pas toujours que le runtime WebView2 est installé et fonctionnel pour les applications. Microsoft recommande le runtime Evergreen WebView2 pour les applications car il est partagé, mis à jour automatiquement, et le petit programme d'amorçage (Evergreen Bootstrapper) télécharge le runtime correspondant à l'architecture de l'appareil.

Lorsque WebView2 est nécessaire, Google TTS pour NVDA propose des boutons pour télécharger le programme d'amorçage en ligne Evergreen de Microsoft, ouvrir la page WebView2 de Microsoft pour les installateurs hors ligne ou les paquets à version fixe, ou reporter le changement à plus tard. NVDA continue d'utiliser le synthétiseur précédent jusqu'à ce que WebView2 soit disponible.

Si Windows ne peut pas ouvrir la page de téléchargement, l'extension affiche l'adresse de téléchargement dans un champ en lecture seule étiqueté et inclut un bouton **Copier le lien** afin que vous puissiez coller manuellement l'adresse dans un navigateur.

Pour un ordinateur connecté à Internet, téléchargez le programme d'amorçage Evergreen Microsoft Edge WebView2 ici : [Télécharger le runtime Microsoft Edge WebView2](https://go.microsoft.com/fwlink/p/?LinkId=2124703).

Exécutez le programme d'installation, redémarrez NVDA, puis sélectionnez à nouveau **Google TTS For NVDA**. Pour les installateurs hors ligne ou un paquet runtime WebView2 à version fixe, ouvrez la page WebView2 de Microsoft : [Microsoft Edge WebView2](https://developer.microsoft.com/microsoft-edge/webview2).

## Remarques

* Vous n'avez pas besoin de garder une fenêtre de navigateur Google Chrome, Microsoft Edge ou Brave ouverte pendant que vous utilisez NVDA. L'extension se connecte et traite automatiquement la parole en arrière-plan.
* Lorsque NVDA parle pour la première fois après le démarrage, les voix peuvent prendre un bref instant pour s'initialiser.

## Contributions de la communauté

Nous apprécions les demandes d'extraction (pull requests) de la communauté. Une contribution peut être acceptée lorsque le code s'exécute de manière fiable, s'intègre à la logique et à l'interface existantes de l'extension, évite d'introduire des régressions dans d'autres fonctionnalités, n'interfère pas avec d'autres extensions NVDA ou avec NVDA lui-même, n'affaiblit pas la sécurité de l'extension et ne collecte pas de données utilisateur sans autorisation.

## Assistance et contact

Si vous avez des questions, des commentaires ou besoin d'aide, n'hésitez pas à contacter l'équipe de développement :

* **Nguyen Anh Duc :** [ducna1803@gmail.com](mailto:ducna1803@gmail.com) | [t.me/anhduc1803](https://t.me/anhduc1803)
* **Dao Duc Trung :** [trung@ddt.one](mailto:trung@ddt.one) | [t.me/Daoductrung](https://t.me/Daoductrung)
* **Pham Hung Vuong :** [hungvuong106206@gmail.com](mailto:hungvuong106206@gmail.com) | [t.me/phamhungvuong302](https://t.me/phamhungvuong302)
