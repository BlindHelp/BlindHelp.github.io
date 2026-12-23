---
title: "Gradium Phonon  - 165 voix multilingues légères pour le TTS local"
permalink: "/gradium-phonon--165-voix-multilingues-légères-pour-le-tts-local/"
layout: post
author: BlindHelp
---

<footer>Publié le Mercredi 23 Décembre 2026</footer>


# Voix Phonon : le catalogue vocal open-source pour la synthèse embarquée

**Gradium Phonon** est une famille de modèles de synthèse vocale (TTS) ultra-légers et réactifs, conçus pour fonctionner **directement sur votre appareil** (ordinateur, smartphone ou navigateur), sans connexion Internet ni envoi de vos textes vers un serveur externe. Grâce à son catalogue de **165 voix prêtes à l'emploi** réparties sur 15 langues (dont 15 voix françaises), Phonon offre une qualité vocale naturelle, une latence quasi instantanée et une confidentialité totale pour vos lectures quotidiennes ou vos projets logiciels.

Le dépôt **Phonon voices** rassemble 165 voix prêtes à l'emploi pour le modèle de synthèse vocale embarquée Phonon de Gradium, incluant 153 voix multilingues réparties sur 17 variantes régionales (dont 15 en français) ainsi que 12 voix de personnages fictifs en anglais. Distribuée sous licence libre Apache 2.0, chaque voix se présente sous la forme d'un fichier d'empreinte numérique directement exploitable sans clonage préalable.

Pour explorer la liste complète et écouter les extraits audio, consultez la page du projet sur [Hugging Face](https://huggingface.co) ou parcourez le récapitulatif ci-dessous.

## [Voix Phonon](https://huggingface.co)

**165 voix pour [Phonon](https://gradium.ai)** : 153 voix du catalogue Gradium réparties sur 17 locales, ainsi que 12 voix de personnages en anglais. Chaque voix est un embedding au format `.safetensors` que Phonon utilise directement, sans clonage (format `ba7a5a45@300` : un tenseur `speaker_wavs`, `1×512×125`, `float32`). Chaque voix ci-dessous dispose d'un échantillon audio écoutable directement : les voix italiennes, arabes, hindi, suédoises, coréennes, polonaises, néerlandaises, finnoises, norvégiennes et japonaises utilisent le modèle Phonon 40m de leur langue, tandis que les autres reposent sur Phonon S (31M).

## Répartition et structure des fichiers par langue

*(Note : Tous les chemins complets des échantillons audio suivent le modèle `samples/<langue>/<locale>/<genre>/<rang>_<nom>_<id>.ogg` sur [gradium/phonon-voices](https://huggingface.co).)*

* **🇺🇸 🇬🇧 Anglais (30 voix du catalogue + 12 personnages)**
  * **Répartition par locale :** La collection compte 15 voix américaines (`en-US`, dont 8 femmes et 7 hommes) et 15 voix britanniques (`en-GB`, dont 8 femmes et 7 hommes).
  * **Structure des liens :** Utilisez `samples/en/en-US/` ou `samples/en/en-GB/` dans le chemin de base (exemples : `samples/en/en-US/female/1_Zoey_NbpkqMVS3CJeq2j8.ogg` ou `samples/en/en-GB/male/1_Alfie_X6NceqF285Gr04gb.ogg`).

* **🇫🇷 Français (15 voix)**
  * **Aperçu des voix :** Le catalogue français inclut 9 voix féminines (comme Noémie et Coralie) et 6 voix masculines (comme Augustin).
  * **Structure des liens :** Chaque fichier audio suit le modèle `samples/fr/fr-FR/<genre>/<rang>_<nom>_<id>.ogg` (par exemple `samples/fr/fr-FR/female/1_Noémie_FXxJ9mANRq6BCTX5.ogg`).

* **🇩🇪 Allemand (13 voix)**
  * **Aperçu des voix :** Le répertoire allemand regroupe 7 voix féminines (comme Nele et Jette) et 6 voix masculines (comme Anton et Mirko).
  * **Structure des liens :** Utilisez `samples/de/de-DE/` (exemple : `samples/de/de-DE/female/1_Nele_2A2fFf8SkDEJ8nzx.ogg`).

* **🇪🇸 🇲🇽 Espagnol ES & MX (25 voix)**
  * **Répartition par locale :** L'espagnol regroupe 13 voix d'Espagne (`es-ES`, 7 femmes et 6 hommes) et 12 voix du Mexique (`es-MX`, 6 femmes et 6 hommes).
  * **Structure des liens :** Utilisez `samples/es/es-ES/` ou `samples/es/es-MX/` (exemples : `samples/es/es-ES/female/1_Noa_b6FvJAiokjdqIti4.ogg` ou `samples/es/es-MX/male/1_Lalo_F05gqkzX7WhKVpSL.ogg`).

* **🇧🇷 Portugais du Brésil (12 voix)**
  * **Aperçu des voix :** La collection comprend 6 voix féminines (comme Manuela-Lu) et 6 voix masculines (comme Davi).
  * **Structure des liens :** Utilisez `samples/pt/pt-BR/` (exemple : `samples/pt/pt-BR/female/1_Manuela-Lu_KgC2Nqnjj48NUiyV.ogg`).

* **🇮🇹 Italien (6 voix)**
  * **Aperçu des voix :** Le catalogue compte 3 voix féminines (Giulia, Martina, Francesca) et 3 voix masculines (Luca, Matteo, Corrado).
  * **Structure des liens :** Utilisez `samples/it/it-IT/` (exemple : `samples/it/it-IT/female/1_Giulia_63hMklyfBFgOe0Im.ogg`).

* **🇸🇦 Arabe (6 voix)**
  * **Aperçu des voix :** Inclut 3 voix féminines (Asma, Zainab, Tala) et 3 voix masculines (Ammar, Bilal, Suhaib).
  * **Structure des liens :** Utilisez `samples/ar/ar-SA/` ou la locale correspondante dans `samples/ar/` (exemple : `samples/ar/ar-SA/female/1_Asma_RX79B6PN2qWr6sGA.ogg`).

* **🇮🇳 Hindi (6 voix)**
  * **Aperçu des voix :** Inclut 3 voix féminines (Neha, Priya, Shreya) et 3 voix masculines (Siddharth, Aditya, Rahul).
  * **Structure des liens :** Utilisez `samples/hi/hi-IN/` (exemple : `samples/hi/hi-IN/female/1_Neha_SQgpIzX5a9SGAWKG.ogg`).

* **🇸🇪 Suédois (6 voix)**
  * **Aperçu des voix :** Inclut 3 voix féminines (Lovisa, Maja, Saga) et 3 voix masculines (Mattias, Gustav, Fredrik).
  * **Structure des liens :** Utilisez `samples/sv/sv-SE/` (exemple : `samples/sv/sv-SE/female/1_Lovisa_P8ikEI8UDKhWxyEN.ogg`).

* **🇰🇷 Coréen (6 voix)**
  * **Aperçu des voix :** Inclut 3 voix féminines (Yerin, Mijin, Hyesun) et 3 voix masculines (Hyunwoo, Jinwoo, Kyungmin).
  * **Structure des liens :** Utilisez `samples/ko/ko-KR/` (exemple : `samples/ko/ko-KR/female/1_Yerin_m53CDWnTOObw46D8.ogg`).

* **🇵🇱 Polonais (6 voix)**
  * **Aperçu des voix :** Inclut 3 voix féminines (Karolina, Marta, Natalia) et 3 voix masculines (Paweł, Łukasz, Michał).
  * **Structure des liens :** Utilisez `samples/pl/pl-PL/` (exemple : `samples/pl/pl-PL/female/1_Karolina_AdkkAibS2NuBXIoo.ogg`).

* **🇳🇱 Néerlandais (6 voix)**
  * **Aperçu des voix :** Inclut 3 voix féminines (Ingrid, Eva, Annemiek) et 3 voix masculines (Thijs, Rutger, Maarten).
  * **Structure des liens :** Utilisez `samples/nl/nl-NL/` (exemple : `samples/nl/nl-NL/female/1_Ingrid_TMGTBijOEMQhDd6x.ogg`).

* **🇫🇮 Finnois (5 voix)**
  * **Aperçu des voix :** Inclut 2 voix féminines (Emmi, Aino) et 3 voix masculines (Sami, Petri, Juha).
  * **Structure des liens :** Utilisez `samples/fi/fi-FI/` (exemple : `samples/fi/fi-FI/female/1_Emmi_gfk9VOQEKFfIIUez.ogg`).

* **🇳🇴 Norvégien (5 voix)**
  * **Aperçu des voix :** Inclut 2 voix féminines (Hanne, Marte) et 3 voix masculines (Eirik, Morten, Kjetil).
  * **Structure des liens :** Utilisez `samples/no/no-NO/` (exemple : `samples/no/no-NO/female/1_Hanne_TpKpxbBelOMORwqI.ogg`).

* **🇯🇵 Japonais (6 voix)**
  * **Aperçu des voix :** Inclut 3 voix féminines (Yui, Rina, Haruka) et 3 voix masculines (Kenji, Takumi, Haruto).
  * **Structure des liens :** Utilisez `samples/ja/ja-JP/` (exemple : `samples/ja/ja-JP/female/1_Yui_hbEXKABK1hUi4NQZ.ogg`).

* **🎭 Personnages anglais (12 voix)**
  * **Contenu et accès :** Cette catégorie rassemble 12 voix de fiction (telles que Captain Silas Blackwater ou Morwenna of the Deep) stockées dans le dossier `samples/en/characters/` et référencées avec leurs identifiants dans le fichier `voices.jsonl`.

## Exemple d'échantillon audio (Sample)

| Language | Genre | Voice | Voice ID | Sample |
| :--- | :--- | :--- | :--- | :--- |
| 🇺🇸 English (US) | Female | 1 Zoey | NbpkqMVS3CJeq2j8 | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/en/en-us/female/1_zoey_NbpkqMVS3CJeq2j8.ogg"></audio> |
| 🇺🇸 English (US) | Female | 2 Juniper | NIWIOv5vTi5eRMj8 | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/en/en-us/female/2_juniper_NIWIOv5vTi5eRMj8.ogg"></audio> |
| 🇺🇸 English (US) | Female | 3 Everly | vjFyp2BcCyTlUmYb | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/en/en-us/female/3_everly_vjFyp2BcCyTlUmYb.ogg"></audio> |
| 🇺🇸 English (US) | Female | 4 Harper | 4SZHfMpw-p46Ywgs | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/en/en-us/female/4_harper_4SZHfMpw-p46Ywgs.ogg"></audio> |
| 🇺🇸 English (US) | Female | 5 Hadley | bXwrkHhURL1VFJdG | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/en/en-us/female/5_hadley_bXwrkHhURL1VFJdG.ogg"></audio> |
| 🇺🇸 English (US) | Female | 6 Delia | nGzMHMPAWGaJFHOo | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/en/en-us/female/6_delia_nGzMHMPAWGaJFHOo.ogg"></audio> |
| 🇺🇸 English (US) | Male | 1 Easton | LMDIYE0Oa377Qh6Z | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/en/en-us/male/1_easton_LMDIYE0Oa377Qh6Z.ogg"></audio> |
| 🇺🇸 English (US) | Male | 2 Micah | 40QrMVgAxFiUnP9f | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/en/en-us/male/2_micah_40QrMVgAxFiUnP9f.ogg"></audio> |
| 🇺🇸 English (US) | Male | 3 Trevor | 0zLApsZfVLLNaEGl | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/en/en-us/male/3_trevor_0zLApsZfVLLNaEGl.ogg"></audio> |
| 🇺🇸 English (US) | Male | 4 Russell | _6Aslh2DxfmnRLmP | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/en/en-us/male/4_russell__6Aslh2DxfmnRLmP.ogg"></audio> |
| 🇺🇸 English (US) | Male | 5 Preston | qIxlZ7Ei8KvWlyQH | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/en/en-us/male/5_preston_qIxlZ7Ei8KvWlyQH.ogg"></audio> |
| 🇺🇸 English (US) | Male | 6 Miles | d9XCyhjo4JhkHF1d | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/en/en-us/male/6_miles_d9XCyhjo4JhkHF1d.ogg"></audio> |
| 🇬🇧 English (UK) | Female | 1 Maeve | 6PWnV0Nq4wu7RVBT | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/en/en-gb/female/1_maeve_6PWnV0Nq4wu7RVBT.ogg"></audio> |
| 🇬🇧 English (UK) | Female | 2 Freya | GgfEkEJtxZR7gnpy | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/en/en-gb/female/2_freya_GgfEkEJtxZR7gnpy.ogg"></audio> |
| 🇬🇧 English (UK) | Female | 3 Pippa | uem82D50GRv2Dwma | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/en/en-gb/female/3_pippa_uem82D50GRv2Dwma.ogg"></audio> |
| 🇬🇧 English (UK) | Female | 4 Elodie Rose | y9bQqIDnyxwqK01t | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/en/en-gb/female/4_elodie_rose_y9bQqIDnyxwqK01t.ogg"></audio> |
| 🇬🇧 English (UK) | Female | 5 Imogen | gDT1nz7Ie36ZhL-C | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/en/en-gb/female/5_imogen_gDT1nz7Ie36ZhL-C.ogg"></audio> |
| 🇬🇧 English (UK) | Female | 6 Lottie | m9MxpY6IUGXtWp76 | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/en/en-gb/female/6_lottie_m9MxpY6IUGXtWp76.ogg"></audio> |
| 🇬🇧 English (UK) | Female | 7 Bryony | gfP44RlHwr2kEwk7 | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/en/en-gb/female/7_bryony_gfP44RlHwr2kEwk7.ogg"></audio> |
| 🇬🇧 English (UK) | Male | 1 Alfie | X6NceqF285Gr04gb | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/en/en-gb/male/1_alfie_X6NceqF285Gr04gb.ogg"></audio> |
| 🇬🇧 English (UK) | Male | 2 Hugh | YyKcxPG7iIgS3jsK | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/en/en-gb/male/2_hugh_YyKcxPG7iIgS3jsK.ogg"></audio> |
| 🇬🇧 English (UK) | Male | 3 Edwin | zUCxzrOrugTSis03 | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/en/en-gb/male/3_edwin_zUCxzrOrugTSis03.ogg"></audio> |
| 🇬🇧 English (UK) | Male | 4 Spencer | JOW0vchyswkQUMDS | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/en/en-gb/male/4_spencer_JOW0vchyswkQUMDS.ogg"></audio> |
| 🇬🇧 English (UK) | Male | 5 Toby | dME3IWyZBvmh1n1q | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/en/en-gb/male/5_toby_dME3IWyZBvmh1n1q.ogg"></audio> |
| 🇬🇧 English (UK) | Male | 6 Teddy | Zn7g6NxLqXlJb7Qi | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/en/en-gb/male/6_teddy_Zn7g6NxLqXlJb7Qi.ogg"></audio> |
| 🇫🇷 French | Female | 1 Noémie | FXxJ9mANRq6BCTX5 | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/fr/fr-fr/female/1_noemie_FXxJ9mANRq6BCTX5.ogg"></audio> |
| 🇫🇷 French | Female | 2 Coralie | ZeSg853xFACESHHI | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/fr/fr-fr/female/2_coralie_ZeSg853xFACESHHI.ogg"></audio> |
| 🇫🇷 French | Female | 3 Tiphaine | 0fvH6XAKvA748v2v | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/fr/fr-fr/female/3_tiphaine_0fvH6XAKvA748v2v.ogg"></audio> |
| 🇫🇷 French | Female | 4 Maëlys | s048cR1l2Jmu4k3B | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/fr/fr-fr/female/4_maelys_s048cR1l2Jmu4k3B.ogg"></audio> |
| 🇫🇷 French | Female | 5 Orianne | TUk4X11S6UytB3G6 | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/fr/fr-fr/female/5_orianne_TUk4X11S6UytB3G6.ogg"></audio> |
| 🇫🇷 French | Female | 6 Solène | YhIHaAfQ0cQPDV9R | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/fr/fr-fr/female/6_solene_YhIHaAfQ0cQPDV9R.ogg"></audio> |
| 🇫🇷 French | Female | 7 Ninon | qtPlUYAZ4EJDuWMm | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/fr/fr-fr/female/7_ninon_qtPlUYAZ4EJDuWMm.ogg"></audio> |
| 🇫🇷 French | Female | 8 Lilou | 4iKxBtHBRzr1YOph | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/fr/fr-fr/female/8_lilou_4iKxBtHBRzr1YOph.ogg"></audio> |
| 🇫🇷 French | Female | 9 Hélène | Vvakv7iWZCUrBooR | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/fr/fr-fr/female/9_helene_Vvakv7iWZCUrBooR.ogg"></audio> |
| 🇫🇷 French | Male | 1 Augustin | Tek4tJXiX6_yvXq7 | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/fr/fr-fr/male/1_augustin_Tek4tJXiX6_yvXq7.ogg"></audio> |
| 🇫🇷 French | Male | 2 Arnaud | aXMVwiUhITMrwPzd | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/fr/fr-fr/male/2_arnaud_aXMVwiUhITMrwPzd.ogg"></audio> |
| 🇫🇷 French | Male | 3 Jules | YKeBw3OV1RgpdhLh | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/fr/fr-fr/male/3_jules_YKeBw3OV1RgpdhLh.ogg"></audio> |
| 🇫🇷 French | Male | 4 Baptiste | rqqeErpASHVQXHDd | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/fr/fr-fr/male/4_baptiste_rqqeErpASHVQXHDd.ogg"></audio> |
| 🇫🇷 French | Male | 5 Lucien | LIv4NaG8ay4Mhqtd | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/fr/fr-fr/male/5_lucien_LIv4NaG8ay4Mhqtd.ogg"></audio> |
| 🇫🇷 French | Male | 6 Marius | biuhvu17TxVKOcyy | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/fr/fr-fr/male/6_marius_biuhvu17TxVKOcyy.ogg"></audio> |
| 🇩🇪 German | Female | 1 Nele | 2A2fFf8SkDEJ8nzx | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/de/de-de/female/1_nele_2A2fFf8SkDEJ8nzx.ogg"></audio> |
| 🇩🇪 German | Female | 2 Jette | 4Mn9VfG2wsLLEzi5 | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/de/de-de/female/2_jette_4Mn9VfG2wsLLEzi5.ogg"></audio> |
| 🇩🇪 German | Female | 3 Annika | p6Uutkyi3j2iNAUu | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/de/de-de/female/3_annika_p6Uutkyi3j2iNAUu.ogg"></audio> |
| 🇩🇪 German | Female | 4 Jule | MxhgvuHuUER7qjmL | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/de/de-de/female/4_jule_MxhgvuHuUER7qjmL.ogg"></audio> |
| 🇩🇪 German | Female | 5 Lotta | MOrDPn052KUlnKXk | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/de/de-de/female/5_lotta_MOrDPn052KUlnKXk.ogg"></audio> |
| 🇩🇪 German | Female | 6 Josefine | yadpmqsHVrYC0NJp | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/de/de-de/female/6_josefine_yadpmqsHVrYC0NJp.ogg"></audio> |
| 🇩🇪 German | Female | 7 Svea | Adoh4wA9tp5QXJi9 | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/de/de-de/female/7_svea_Adoh4wA9tp5QXJi9.ogg"></audio> |
| 🇩🇪 German | Male | 1 Anton | 3ZKKapPOvuWFcw9f | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/de/de-de/male/1_anton_3ZKKapPOvuWFcw9f.ogg"></audio> |
| 🇩🇪 German | Male | 2 Mirko | Xn9xDzqSSr4xGTNg | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/de/de-de/male/2_mirko_Xn9xDzqSSr4xGTNg.ogg"></audio> |
| 🇩🇪 German | Male | 3 Mats | Kf5m22mROozoMWj3 | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/de/de-de/male/3_mats_Kf5m22mROozoMWj3.ogg"></audio> |
| 🇩🇪 German | Male | 4 Henrik | yyS1KYWs6mXoEw7D | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/de/de-de/male/4_henrik_yyS1KYWs6mXoEw7D.ogg"></audio> |
| 🇩🇪 German | Male | 5 Leon | 20zdyYrQPzKlCwkk | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/de/de-de/male/5_leon_20zdyYrQPzKlCwkk.ogg"></audio> |
| 🇩🇪 German | Male | 6 Mika | R3uU1GTAZJotUhUs | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/de/de-de/male/6_mika_R3uU1GTAZJotUhUs.ogg"></audio> |
| 🇪🇸 Spanish (Spain) | Female | 1 Noa | b6FvJAiokjdqIti4 | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/es/es-es/female/1_noa_b6FvJAiokjdqIti4.ogg"></audio> |
| 🇪🇸 Spanish (Spain) | Female | 2 Lucía Sol | 3p0eIGbkmny71GlA | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/es/es-es/female/2_lucia_sol_3p0eIGbkmny71GlA.ogg"></audio> |
| 🇪🇸 Spanish (Spain) | Female | 3 Candela | c9wqBDmQiBie5q6Y | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/es/es-es/female/3_candela_c9wqBDmQiBie5q6Y.ogg"></audio> |
| 🇪🇸 Spanish (Spain) | Female | 4 Celia | rmLBOdHrfkFym9MM | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/es/es-es/female/4_celia_rmLBOdHrfkFym9MM.ogg"></audio> |
| 🇪🇸 Spanish (Spain) | Female | 5 Alba | u2UscyAnHilpiwmf | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/es/es-es/female/5_alba_u2UscyAnHilpiwmf.ogg"></audio> |
| 🇪🇸 Spanish (Spain) | Female | 6 Alicia | 4701YgRXjkBcg6sL | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/es/es-es/female/6_alicia_4701YgRXjkBcg6sL.ogg"></audio> |
| 🇪🇸 Spanish (Spain) | Female | 7 Nerea | EQcQFGkYfMn5YJgx | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/es/es-es/female/7_nerea_EQcQFGkYfMn5YJgx.ogg"></audio> |
| 🇪🇸 Spanish (Spain) | Male | 1 Marcos | jvPx8j8zLGQ3utZz | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/es/es-es/male/1_marcos_jvPx8j8zLGQ3utZz.ogg"></audio> |
| 🇪🇸 Spanish (Spain) | Male | 2 Borja | tIjCgP8v3RY8UpgM | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/es/es-es/male/2_borja_tIjCgP8v3RY8UpgM.ogg"></audio> |
| 🇪🇸 Spanish (Spain) | Male | 3 Iker | t-_TS1e-0GzDAX02 | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/es/es-es/male/3_iker_t-_TS1e-0GzDAX02.ogg"></audio> |
| 🇪🇸 Spanish (Spain) | Male | 4 Nuno | fghJGlv90qu8OJ36 | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/es/es-es/male/4_nuno_fghJGlv90qu8OJ36.ogg"></audio> |
| 🇪🇸 Spanish (Spain) | Male | 5 Izan | Ejb29qHnSOK0cIHY | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/es/es-es/male/5_izan_Ejb29qHnSOK0cIHY.ogg"></audio> |
| 🇪🇸 Spanish (Spain) | Male | 6 Guillermo | FaLVVqpFQcDOtq45 | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/es/es-es/male/6_guillermo_FaLVVqpFQcDOtq45.ogg"></audio> |
| 🇲🇽 Spanish (Mexico) | Female | 1 Rebeca | Sx8m6WdXBG06zwZT | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/es/es-mx/female/1_rebeca_Sx8m6WdXBG06zwZT.ogg"></audio> |
| 🇲🇽 Spanish (Mexico) | Female | 2 Regina | s58clrg2fe0MO7Y- | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/es/es-mx/female/2_regina_s58clrg2fe0MO7Y-.ogg"></audio> |
| 🇲🇽 Spanish (Mexico) | Female | 3 Danae | evfxKSxpDIhmsNoq | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/es/es-mx/female/3_danae_evfxKSxpDIhmsNoq.ogg"></audio> |
| 🇲🇽 Spanish (Mexico) | Female | 4 Azucena | KJpIQlbYrZPA4aLq | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/es/es-mx/female/4_azucena_KJpIQlbYrZPA4aLq.ogg"></audio> |
| 🇲🇽 Spanish (Mexico) | Female | 5 Jimena | qG5BXOJYrKEnXLIX | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/es/es-mx/female/5_jimena_qG5BXOJYrKEnXLIX.ogg"></audio> |
| 🇲🇽 Spanish (Mexico) | Female | 6 Ximena | VDwnGxAo68C8U8vC | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/es/es-mx/female/6_ximena_VDwnGxAo68C8U8vC.ogg"></audio> |
| 🇲🇽 Spanish (Mexico) | Male | 1 Lalo | F05gqkzX7WhKVpSL | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/es/es-mx/male/1_lalo_F05gqkzX7WhKVpSL.ogg"></audio> |
| 🇲🇽 Spanish (Mexico) | Male | 2 Aldo | ax7dW1XB0eiMfHgO | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/es/es-mx/male/2_aldo_ax7dW1XB0eiMfHgO.ogg"></audio> |
| 🇲🇽 Spanish (Mexico) | Male | 3 Yael | ALczEazoF4n6PmGl | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/es/es-mx/male/3_yael_ALczEazoF4n6PmGl.ogg"></audio> |
| 🇲🇽 Spanish (Mexico) | Male | 4 Ulises | G5HLUsQd659UtRe7 | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/es/es-mx/male/4_ulises_G5HLUsQd659UtRe7.ogg"></audio> |
| 🇲🇽 Spanish (Mexico) | Male | 5 Leonel | BkuASiOJRrJEB5qA | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/es/es-mx/male/5_leonel_BkuASiOJRrJEB5qA.ogg"></audio> |
| 🇲🇽 Spanish (Mexico) | Male | 6 Nico | PwgPEaweQILZdGc4 | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/es/es-mx/male/6_nico_PwgPEaweQILZdGc4.ogg"></audio> |
| 🇧🇷 Portuguese (Brazil) | Female | 1 Manuela-Lu | KgC2Nqnjj48NUiyV | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/pt/pt-br/female/1_manuela_lu_KgC2Nqnjj48NUiyV.ogg"></audio> |
| 🇧🇷 Portuguese (Brazil) | Female | 2 Isadora | CtNvKUUMrx1h56ih | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/pt/pt-br/female/2_isadora_CtNvKUUMrx1h56ih.ogg"></audio> |
| 🇧🇷 Portuguese (Brazil) | Female | 3 Débora | K8mj96kYHMy8q3Hb | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/pt/pt-br/female/3_debora_K8mj96kYHMy8q3Hb.ogg"></audio> |
| 🇧🇷 Portuguese (Brazil) | Female | 4 Rafaela | 6k6cRt7QJfm5ChrH | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/pt/pt-br/female/4_rafaela_6k6cRt7QJfm5ChrH.ogg"></audio> |
| 🇧🇷 Portuguese (Brazil) | Female | 5 Clarice | sGCMzFIA53ppIngM | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/pt/pt-br/female/5_clarice_sGCMzFIA53ppIngM.ogg"></audio> |
| 🇧🇷 Portuguese (Brazil) | Female | 6 Flávia | gOc90Rjmv5CobHCj | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/pt/pt-br/female/6_flavia_gOc90Rjmv5CobHCj.ogg"></audio> |
| 🇧🇷 Portuguese (Brazil) | Male | 1 Davi | NuUr_x5V90hSHzCJ | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/pt/pt-br/male/1_davi_NuUr_x5V90hSHzCJ.ogg"></audio> |
| 🇧🇷 Portuguese (Brazil) | Male | 2 Igor | l7520SIXi14iEamd | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/pt/pt-br/male/2_igor_l7520SIXi14iEamd.ogg"></audio> |
| 🇧🇷 Portuguese (Brazil) | Male | 3 Kauã | 6HftnVU1XqVBJS8t | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/pt/pt-br/male/3_kaua_6HftnVU1XqVBJS8t.ogg"></audio> |
| 🇧🇷 Portuguese (Brazil) | Male | 4 Vitor | mWgyMRkFED70QxQv | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/pt/pt-br/male/4_vitor_mWgyMRkFED70QxQv.ogg"></audio> |
| 🇧🇷 Portuguese (Brazil) | Male | 5 Otávio | JYtmeaysoaR0Wybf | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/pt/pt-br/male/5_otavio_JYtmeaysoaR0Wybf.ogg"></audio> |
| 🇧🇷 Portuguese (Brazil) | Male | 6 Marcelo | qDeAnE4L4bk0BRz1 | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/pt/pt-br/male/6_marcelo_qDeAnE4L4bk0BRz1.ogg"></audio> |
| 🇮🇹 Italian | Female | 1 Giulia | 63hMklyfBFgOe0Im | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/it/it-it/female/1_giulia_63hMklyfBFgOe0Im.ogg"></audio> |
| 🇮🇹 Italian | Female | 2 Martina | WBWFrHMTL955tQO7 | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/it/it-it/female/2_martina_WBWFrHMTL955tQO7.ogg"></audio> |
| 🇮🇹 Italian | Female | 3 Francesca | 1QupXFbRKqU8ni74 | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/it/it-it/female/3_francesca_1QupXFbRKqU8ni74.ogg"></audio> |
| 🇮🇹 Italian | Male | 1 Luca | BxI28qurKTzagdm8 | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/it/it-it/male/1_luca_BxI28qurKTzagdm8.ogg"></audio> |
| 🇮🇹 Italian | Male | 2 Matteo | 7P5WbpIP4WLo1Py8 | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/it/it-it/male/2_matteo_7P5WbpIP4WLo1Py8.ogg"></audio> |
| 🇮🇹 Italian | Male | 3 Corrado | G6wDuPnpBxf1NQIz | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/it/it-it/male/3_corrado_G6wDuPnpBxf1NQIz.ogg"></audio> |
| 🇸🇦 Arabic | Female | 1 Asma | RX79B6PN2qWr6sGA | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/ar/ar/female/1_asma_RX79B6PN2qWr6sGA.ogg"></audio> |
| 🇸🇦 Arabic | Female | 2 Zainab | PUoFLcuDs7uLLVcB | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/ar/ar/female/2_zainab_PUoFLcuDs7uLLVcB.ogg"></audio> |
| 🇸🇦 Arabic | Female | 3 Tala | ZNlfF1JSkEzvVvzA | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/ar/ar/female/3_tala_ZNlfF1JSkEzvVvzA.ogg"></audio> |
| 🇸🇦 Arabic | Male | 1 Ammar | tXOcU3EZ6Iigoooy | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/ar/ar/male/1_ammar_tXOcU3EZ6Iigoooy.ogg"></audio> |
| 🇸🇦 Arabic | Male | 2 Bilal | mEJ34ERFCMzvH7hM | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/ar/ar/male/2_bilal_mEJ34ERFCMzvH7hM.ogg"></audio> |
| 🇸🇦 Arabic | Male | 3 Suhaib | wqZDmYnNtlsuBaDn | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/ar/ar/male/3_suhaib_wqZDmYnNtlsuBaDn.ogg"></audio> |
| 🇮🇳 Hindi | Female | 1 Neha | SQgpIzX5a9SGAWKG | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/hi/hi-in/female/1_neha_SQgpIzX5a9SGAWKG.ogg"></audio> |
| 🇮🇳 Hindi | Female | 2 Priya | jFWJL3QSYTW93PXP | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/hi/hi-in/female/2_priya_jFWJL3QSYTW93PXP.ogg"></audio> |
| 🇮🇳 Hindi | Female | 3 Shreya | kZLaGesrIKfpKwyV | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/hi/hi-in/female/3_shreya_kZLaGesrIKfpKwyV.ogg"></audio> |
| 🇮🇳 Hindi | Male | 1 Siddharth | Rvx7upiOiOQ1q1mC | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/hi/hi-in/male/1_siddharth_Rvx7upiOiOQ1q1mC.ogg"></audio> |
| 🇮🇳 Hindi | Male | 2 Aditya | jVVCNYgum8HHwQ3e | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/hi/hi-in/male/2_aditya_jVVCNYgum8HHwQ3e.ogg"></audio> |
| 🇮🇳 Hindi | Male | 3 Rahul | PvPzJDkSRwW4LuQK | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/hi/hi-in/male/3_rahul_PvPzJDkSRwW4LuQK.ogg"></audio> |
| 🇸🇪 Swedish | Female | 1 Lovisa | P8ikEI8UDKhWxyEN | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/sv/sv-se/female/1_lovisa_P8ikEI8UDKhWxyEN.ogg"></audio> |
| 🇸🇪 Swedish | Female | 2 Maja | q7ZenNgV6r3XSqGz | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/sv/sv-se/female/2_maja_q7ZenNgV6r3XSqGz.ogg"></audio> |
| 🇸🇪 Swedish | Female | 3 Saga | FYQOG9zCxVD3xpaD | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/sv/sv-se/female/3_saga_FYQOG9zCxVD3xpaD.ogg"></audio> |
| 🇸🇪 Swedish | Male | 1 Mattias | PiP1wSh70Cudzh8r | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/sv/sv-se/male/1_mattias_PiP1wSh70Cudzh8r.ogg"></audio> |
| 🇸🇪 Swedish | Male | 2 Gustav | Ziz51z9s7PXM52FN | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/sv/sv-se/male/2_gustav_Ziz51z9s7PXM52FN.ogg"></audio> |
| 🇸🇪 Swedish | Male | 3 Fredrik | h3eV32E3eQhK6fq7 | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/sv/sv-se/male/3_fredrik_h3eV32E3eQhK6fq7.ogg"></audio> |
| 🇰🇷 Korean | Female | 1 Yerin | m53CDWnTOObw46D8 | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/ko/ko-kr/female/1_yerin_m53CDWnTOObw46D8.ogg"></audio> |
| 🇰🇷 Korean | Female | 2 Mijin | H0WjBRkRqKpzxPh5 | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/ko/ko-kr/female/2_mijin_H0WjBRkRqKpzxPh5.ogg"></audio> |
| 🇰🇷 Korean | Female | 3 Hyesun | HCTEsoihszkrGi2w | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/ko/ko-kr/female/3_hyesun_HCTEsoihszkrGi2w.ogg"></audio> |
| 🇰🇷 Korean | Male | 1 Hyunwoo | 6IV9sp4Tw1mEQxLL | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/ko/ko-kr/male/1_hyunwoo_6IV9sp4Tw1mEQxLL.ogg"></audio> |
| 🇰🇷 Korean | Male | 2 Jinwoo | aQtjZAz2UFAnBlsT | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/ko/ko-kr/male/2_jinwoo_aQtjZAz2UFAnBlsT.ogg"></audio> |
| 🇰🇷 Korean | Male | 3 Kyungmin | QXVwBfAKlTCQJyrp | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/ko/ko-kr/male/3_kyungmin_QXVwBfAKlTCQJyrp.ogg"></audio> |
| 🇵🇱 Polish | Female | 1 Karolina | AdkkAibS2NuBXIoo | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/pl/pl-pl/female/1_karolina_AdkkAibS2NuBXIoo.ogg"></audio> |
| 🇵🇱 Polish | Female | 2 Marta | wzz1LszeW9kOSsYy | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/pl/pl-pl/female/2_marta_wzz1LszeW9kOSsYy.ogg"></audio> |
| 🇵🇱 Polish | Female | 3 Natalia | 3cGDqxECSIwbbKst | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/pl/pl-pl/female/3_natalia_3cGDqxECSIwbbKst.ogg"></audio> |
| 🇵🇱 Polish | Male | 1 Paweł | HRhovt10DHZWtLT9 | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/pl/pl-pl/male/1_pawel_HRhovt10DHZWtLT9.ogg"></audio> |
| 🇵🇱 Polish | Male | 2 Łukasz | 0Pak5sD3E4uyVSpb | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/pl/pl-pl/male/2_lukasz_0Pak5sD3E4uyVSpb.ogg"></audio> |
| 🇵🇱 Polish | Male | 3 Michał | 1JsurIoznDCTSXrT | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/pl/pl-pl/male/3_michal_1JsurIoznDCTSXrT.ogg"></audio> |
| 🇳🇱 Dutch | Female | 1 Ingrid | TMGTBijOEMQhDd6x | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/nl/nl-nl/female/1_ingrid_TMGTBijOEMQhDd6x.ogg"></audio> |
| 🇳🇱 Dutch | Female | 2 Eva | xHb5UQPRvbzBPuhX | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/nl/nl-nl/female/2_eva_xHb5UQPRvbzBPuhX.ogg"></audio> |
| 🇳🇱 Dutch | Female | 3 Annemiek | lrAO0rYsFwoBIdpH | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/nl/nl-nl/female/3_annemiek_lrAO0rYsFwoBIdpH.ogg"></audio> |
| 🇳🇱 Dutch | Male | 1 Thijs | VsPYagmioRP34WvJ | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/nl/nl-nl/male/1_thijs_VsPYagmioRP34WvJ.ogg"></audio> |
| 🇳🇱 Dutch | Male | 2 Rutger | 7PHhi7FbtTtc6KqE | audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/nl/nl-nl/male/2_rutger_7PHhi7FbtTtc6KqE.ogg"></audio> |
| 🇳🇱 Dutch | Male | 3 Maarten | bdMubAaVnuVJ9YoF | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/nl/nl-nl/male/3_maarten_bdMubAaVnuVJ9YoF.ogg"></audio> |
| 🇫🇮 Finnish | Female | 1 Emmi | gfk9VOQEKFfIIUez | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/fi/fi-fi/female/1_emmi_gfk9VOQEKFfIIUez.ogg"></audio> |
| 🇫🇮 Finnish | Female | 2 Aino | GaFJ6DaiBtM9Q0ur | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/fi/fi-fi/female/2_aino_GaFJ6DaiBtM9Q0ur.ogg"></audio> |
| 🇫🇮 Finnish | Male | 1 Sami | NdveHDEwQSnuPmlA | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/fi/fi-fi/male/1_sami_NdveHDEwQSnuPmlA.ogg"></audio> |
| 🇫🇮 Finnish | Male | 2 Petri | FNNORZdLMmuYp91E | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/fi/fi-fi/male/2_petri_FNNORZdLMmuYp91E.ogg"></audio> |
| 🇫🇮 Finnish | Male | 3 Juha | CcbGTEi5TjGqfxy8 | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/fi/fi-fi/male/3_juha_CcbGTEi5TjGqfxy8.ogg"></audio> |
| 🇳🇴 Norwegian | Female | 1 Hanne | TpKpxbBelOMORwqI | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/no/no-no/female/1_hanne_TpKpxbBelOMORwqI.ogg"></audio> |
| 🇳🇴 Norwegian | Female | 2 Marte | SiKWGHafDxoBjXeT | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/no/no-no/female/2_marte_SiKWGHafDxoBjXeT.ogg"></audio> |
| 🇳🇴 Norwegian | Male | 1 Eirik | 6xtZodQeUOVgDiC9 | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/no/no-no/male/1_eirik_6xtZodQeUOVgDiC9.ogg"></audio> |
| 🇳🇴 Norwegian | Male | 2 Morten | Zmp54cW7BVIYDY3P | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/no/no-no/male/2_morten_Zmp54cW7BVIYDY3P.ogg"></audio> |
| 🇳🇴 Norwegian | Male | 3 Kjetil | 43ZbaUGrnA3H4fWf | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/no/no-no/male/3_kjetil_43ZbaUGrnA3H4fWf.ogg"></audio> |
| 🇯🇵 Japanese | Female | 1 Yui | hbEXKABK1hUi4NQZ | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/ja/ja-jp/female/1_yui_hbEXKABK1hUi4NQZ.ogg"></audio> |
| 🇯🇵 Japanese | Female | 2 Rina | NzvUwgIwDOX0yHRH | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/ja/ja-jp/female/2_rina_NzvUwgIwDOX0yHRH.ogg"></audio> |
| 🇯🇵 Japanese | Female | 3 Haruka | DKEh7gWf5QisCWB8 | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/ja/ja-jp/female/3_haruka_DKEh7gWf5QisCWB8.ogg"></audio> |
| 🇯🇵 Japanese | Male | 1 Kenji | P9Jm4SxNHyfNo00n | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/ja/ja-jp/male/1_kenji_P9Jm4SxNHyfNo00n.ogg"></audio> |
| 🇯🇵 Japanese | Male | 2 Takumi | X4bPnlXBXoWuBrEY | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/ja/ja-jp/male/2_takumi_X4bPnlXBXoWuBrEY.ogg"></audio> |
| 🇯🇵 Japanese | Male | 3 Haruto | oTELpIPLXz0V1T0X | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/ja/ja-jp/male/3_haruto_oTELpIPLXz0V1T0X.ogg"></audio> |

---

### Personnages (Characters)

Voix de personnages anglais créées avec Gradium Voice Design.

| Character | Voice ID | Sample |
| :--- | :--- | :--- |
| Captain Silas Blackwater | xPDpsV3F592srkjA | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/en/characters/captain_silas_blackwater_xPDpsV3F592srkjA.ogg"></audio> |
| Morwenna of the Deep | nOykTmcH9ydsGGIc | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/en/characters/morwenna_of_the_deep_nOykTmcH9ydsGGIc.ogg"></audio> |
| Old Mortlake | lX3LavMNdlIbgEHH | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/en/characters/old_mortlake_lX3LavMNdlIbgEHH.ogg"></audio> |
| Azgorath | dGyGDKo2osj7h3s7 | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/en/characters/azgorath_dGyGDKo2osj7h3s7.ogg"></audio> |
| Fennick the Young Elf | cXoIXJ2llS8S0WOW | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/en/characters/fennick_the_young_elf_cXoIXJ2llS8S0WOW.ogg"></audio> |
| The Thing Under the Stairs | GXaSqMEmOg12OIYb | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/en/characters/the_thing_under_the_stairs_GXaSqMEmOg12OIYb.ogg"></audio> |
| Vyrmathrax the Ancient | xO8xQo3BrB8FuI6J | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/en/characters/vyrmathrax_the_ancient_xO8xQo3BrB8FuI6J.ogg"></audio> |
| Grub the Ogre | cYtsRSxV5q9IMehn | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/en/characters/grub_the_ogre_cYtsRSxV5q9IMehn.ogg"></audio> |
| Master Aldric | gSgG5Tor0GPEnqzC | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/en/characters/master_aldric_gSgG5Tor0GPEnqzC.ogg"></audio> |
| The Snow Queen | NIWoEurJHMJjyUTe | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/en/characters/the_snow_queen_NIWoEurJHMJjyUTe.ogg"></audio> |
| Sir Bramwell | y2eiKxtQo2B67deU | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/en/characters/sir_bramwell_y2eiKxtQo2B67deU.ogg"></audio> |
| Fairy Godmother | QXNr0SvkukLB4wPq | <audio controls="" preload="none" src="https://huggingface.co/gradium/phonon-voices/resolve/main/samples/en/characters/fairy_godmother_QXNr0SvkukLB4wPq.ogg"></audio> |

---

## Accès au projet Gradium Phonon Voices sur Hugging Face

### Liens officiels pour accéder au projet

* **Catalogue des voix :** [Dépôt gradium/phonon-voices sur Hugging Face](https://huggingface.co/gradium/phonon-voices) (contenant les 165 voix disponibles).
  * **Objectif :** Explorer les 165 voix disponibles (153 voix réparties sur 17 variantes linguistiques et 12 personnages fantastiques en anglais), tester leur rendu audio directement en ligne et récupérer leur identifiant unique (`Voice ID`).
  * **Exemple :** Pour intégrer une voix française féminine comme **Noémie** ou un personnage anglophone comme **Captain Silas Blackwater**, il suffit d'écouter l'extrait intégré sur la page et de copier son identifiant (par exemple `FXxJ9mANRq6BCTX5` pour Noémie) afin de le référencer dans votre code.

* **Arborescence des fichiers :** [Fichiers du dépôt gradium/phonon-voices](https://huggingface.co/gradium/phonon-voices/tree/main) pour parcourir directement les dossiers `voices/` et `samples/`.
  * **Objectif :** Accéder directement aux fichiers bruts du dépôt (`87,3 Mo` au total) pour télécharger des embeddings vocaux précis, consulter les métadonnées ou récupérer les échantillons audio hors ligne.
  * **Exemple :** Vous pouvez télécharger uniquement le fichier `voices/FXxJ9mANRq6BCTX5.safetensors` (tenseur `float32` prêt à l'emploi sans clonage requis), consulter `voices.jsonl` pour filtrer les voix par âge ou description, ou comparer le rendu d'une même voix selon la taille du modèle dans `samples/31m/` et `samples/98m/`.

* **Collection complète des modèles :** [Collection Phonon par Gradium](https://huggingface.co/collections/gradium/phonon) pour télécharger les modèles TTS associés (de 4,5M à 40M de paramètres).
  * **Objectif :** Télécharger les moteurs de synthèse vocale (TTS) compatibles avec ces voix, conçus pour tourner localement sur appareil ou directement dans un navigateur web, ainsi que tester l'application de démonstration en ligne.
  * **Exemple :** Selon vos contraintes matérielles et linguistiques, vous pouvez récupérer le modèle ultra-léger `gradium/phonon-4.5m-en-9voices` pour de l'embarqué strict en anglais, `gradium/phonon-31m-en` (sous licence Apache 2.0) pour un usage commercial anglophone, ou `gradium/phonon-40m-fr` pour la synthèse vocale en français.

## Exemples pratiques : comment utiliser une voix Phonon

Cette section présente deux manières de générer un fichier audio à partir d'un fichier vocal `.safetensors` (par exemple la voix française **Noémie**, identifiant `FXxJ9mANRq6BCTX5`) avec le modèle français `gradium/phonon-40m-fr`.

> **Note importante concernant l'accès :** Les modèles de la famille `phonon-40m` sont à accès contrôlé sur Hugging Face. Avant la première utilisation, connectez-vous à votre compte gratuit sur Hugging Face, ouvrez la page du modèle (par exemple `gradium/phonon-40m-fr`), activez le bouton pour accepter les conditions d'utilisation, puis authentifiez votre terminal avec la commande `hf auth login`.

### Méthode 1 : en ligne de commande (sans écrire de script)

C'est la méthode la plus directe. Elle permet de générer un fichier audio `.wav` depuis un terminal (Invite de commandes, PowerShell ou Terminal macOS/Linux) en une seule instruction.

**Étape 1 : Installer l'outil officiel `ptts`**
Ouvrez votre terminal et exécutez la commande suivante :

```bash
pip install ptts
```

**Étape 2 : Générer un fichier audio avec une voix du catalogue**
Vous pouvez désigner la voix soit par son prénom, soit par le chemin vers son fichier `.safetensors` téléchargé localement.

* **Option A — En indiquant le nom de la voix (téléchargement automatique) :**
```bash
ptts --model hf://gradium/phonon-40m-fr --lang fr --voice Noémie "Bonjour, ceci est un test de synthèse vocale locale." -o resultat.wav
```

* **Option B — En utilisant un fichier `.safetensors` déjà enregistré sur votre ordinateur :**
```bash
ptts --model hf://gradium/phonon-40m-fr --lang fr --voice FXxJ9mANRq6BCTX5.safetensors "Bonjour, la voix est chargée depuis mon disque dur." -o resultat.wav
```

Une fois la commande terminée, le fichier `resultat.wav` est créé dans votre dossier courant et peut être lu avec n'importe quel lecteur multimédia.

### Méthode 2 : dans un script Python (avec la bibliothèque `ptts`)

Si vous souhaitez intégrer la synthèse vocale dans un programme Python existant ou lire un texte long depuis un fichier, voici un script complet et commenté étape par étape :

```python
import ptts

# 1. Charger le modèle français (40 millions de paramètres)
# Le modèle est téléchargé une seule fois puis conservé en mémoire cache sur votre ordinateur.
moteur_vocal = ptts.TTS("hf://gradium/phonon-40m-fr", lang="fr", quant="q8")
```

### Méthode 3 : automatisation sous Windows avec des scripts (`.bat`) accessibles

Si vous utilisez Windows avec **NVDA** et souhaitez éviter de saisir des commandes longues dans le terminal, vous pouvez créer deux petits assistants interactifs (`.bat`). Une fois lancés par un simple double-clic ou la touche `Entrée`, ils vous guident vocalement étape par étape.

#### 1. Script pour télécharger d'autres voix (`telecharger_autres_voix.bat`)

Ce script vous affiche des invites vocalisées par NVDA : il suffit de saisir la langue, la variante régionale et l'identifiant de la voix pour télécharger à la fois l'échantillon `.ogg` et le fichier vocal `.safetensors` dans votre dossier `C:\Phonon`.

> **Astuce :** Les voix téléchargées sont automatiquement renommées avec le code de leur langue au début (par exemple `en_NbpkqMVS3CJeq2j8.safetensors`), afin que le second script reconnaisse la langue automatiquement.

1. Créez un nouveau document texte dans le dossier `C:\Phonon`.
2. Collez le code suivant :

```bat
@echo off
chcp 65001 >nul
set "BASE=https://huggingface.co"
set /p "CODE=Entrez la langue (ex: en, es, de, it, pt) : "
set /p "LOC=Entrez la locale (ex: en-us, es-es, de-de) : "
set /p "ITEM=Entrez genre/rang_nom_ID : "
for /f "tokens=1,2 delims=/" %%A in ("%ITEM%") do (
  curl -sL "%BASE%/samples/%CODE%/%LOC%/%%A/%%B.ogg" -o "%CODE%_%%B.ogg"
  for /f "tokens=3 delims=_" %%I in ("%%B") do curl -sL "%BASE%/voices/%%I.safetensors" -o "%CODE%_%%I.safetensors"
)
```

3. Enregistrez le fichier sous le nom `telecharger_autres_voix.bat` (en choisissant **Type : Tous les fichiers `*.*`** dans le Bloc-notes).

*(Pour obtenir les paramètres exacts `langue`, `locale` et `genre/rang_nom_ID` des 17 variantes régionales du catalogue, consultez la documentation de [gradium/phonon-voices](https://huggingface.co)).*

#### 2. Script pour tester n'importe quelle voix (`tester_voix_multilingue.bat`)

Pour faire parler une voix étrangère, il faut lui associer le bon modèle linguistique sur Hugging Face (anglais, espagnol, allemand, etc.). Ce second assistant détecte automatiquement le préfixe du fichier (`en_`, `es_`, `de_`) et sélectionne le moteur vocal correspondant.

1. Créez un second document texte dans `C:\Phonon`.
2. Collez le code suivant :

```bat
@echo off
chcp 65001 >nul
set /p "VOIX=Nom du fichier .safetensors (ex: en_NbpkqMVS3CJeq2j8.safetensors) : "
set /p "TEXTE=Phrase a prononcer : "
set "L=%VOIX:~0,2%"
ptts.exe --model "hf://gradium/phonon-40m-%L%" --lang "%L%" --voice "%VOIX%" "%TEXTE%" -o test.wav
start "" test.wav
```

3. Enregistrez le fichier sous le nom `tester_voix_multilingue.bat` (**Type : Tous les fichiers `*.*`**).

#### Comment faire votre premier test

1. Lancez `telecharger_autres_voix.bat` et indiquez par exemple `en`, `en-us` puis `female/1_zoey_NbpkqMVS3CJeq2j8` (ou `es`, `es-es` et `female/1_noa_b6FvJAiokjdqIti4` pour l'espagnol).
2. Ouvrez ensuite `tester_voix_multilingue.bat`, saisissez le nom du fichier `.safetensors` téléchargé (`en_NbpkqMVS3CJeq2j8.safetensors`), écrivez une phrase dans la langue correspondante et appuyez sur `Entrée` : votre lecteur audio par défaut s'ouvrira automatiquement pour lire le résultat.

> **Rappel :** Sur Hugging Face, chaque modèle linguistique (`phonon-40m-en`, `phonon-40m-es`, etc.) nécessite d'accepter ses conditions d'utilisation une première fois sur sa page dédiée, comme pour le modèle français.

# 2. Ajouter manuellement un fichier vocal .safetensors téléchargé depuis Hugging Face
# Remplacez "FXxJ9mANRq6BCTX5.safetensors" par le chemin réel de votre fichier si nécessaire.
moteur_vocal.add_voice("Noemie_Locale", "FXxJ9mANRq6BCTX5.safetensors")

# 3. Définir le texte à prononcer
texte_a_lire = "Bienvenue. Cette phrase est générée entièrement hors ligne sur votre ordinateur."

# 4. Générer et enregistrer le rendu sonore dans un fichier WAV
moteur_vocal.save("sortie_audio.wav", texte_a_lire, voice="Noemie_Locale")

print("Terminé : le fichier sortie_audio.wav a bien été généré.")
```

## Autres solutions simples (sans programmation)

Si vous ne souhaitez pas utiliser de terminal ni écrire de code, plusieurs alternatives permettent d'utiliser ou de tester les voix Phonon avec une interface standard :

* **Tester directement dans votre navigateur web (sans installation) :**
  L'espace officiel [Gradium Phonon sur Hugging Face](https://huggingface.co) exécute le modèle directement dans votre navigateur (Chrome, Edge, Firefox ou Safari). L'interface comporte un champ de saisie de texte standard, une liste déroulante pour sélectionner la langue et la voix, et un bouton de lecture audio.
* **Utiliser un serveur local compatible avec vos outils habituels (via Docker) :**
  Le projet officiel [xn-ptts sur GitHub](https://github.com) permet de lancer Phonon sous forme de serveur local (`http://localhost:8880/v1`) exposant une API standardisée (format compatible OpenAI TTS). Cela permet de connecter Phonon à des logiciels tiers de lecture d'articles, des extensions de navigateur ou des assistants vocaux locaux supportant les serveurs TTS personnalisés.
* **Intégrer Phonon dans votre maison connectée (domotique) :**
  Si vous utilisez la solution domotique open-source [Gladys Assistant](https://gladysassistant.com), une intégration officielle dédiée à Phonon TTS permet de choisir le modèle et la voix via une simple liste dans les paramètres, afin de faire lire vos notifications et alertes sur vos enceintes connectées sans passer par le cloud.

---

*(Note : les détails techniques de commande `ptts`, de gestion de l'accès contrôlé sur Hugging Face et d'intégration proviennent de la documentation officielle [Gradium Phonon](https://gradium.ai), du dépôt [xn-ptts](https://github.com) et de [Gladys Assistant](https://gladysassistant.com)).*

## Utiliser les fichiers `.safetensors` directement dans votre lecteur d'écran (NVDA, JAWS)

Pour les personnes déficientes visuelles qui souhaitent utiliser les voix Phonon au quotidien sans aucune compétence technique, il existe des solutions 100 % accessibles permettant d'importer un fichier `.safetensors` via des menus graphiques standards.

### 1. Extension native pour NVDA : `phononNVDA` (recommandée)

Développée par André Louis pour le lecteur d'écran **NVDA** (Windows 10/11 64 bits, NVDA 2026.1 ou ultérieur), l'extension open-source [phononNVDA sur GitHub](https://github.com/OnjLouis/phononNVDA) intègre directement le moteur Phonon comme synthétiseur vocal hors ligne, avec gestion native du débit, de la hauteur, du volume et de la lecture continue.

**Comment importer un fichier `.safetensors` sans programmation :**

1. **Installer l'extension :** Téléchargez le fichier d'extension `.nvda-addon` depuis la page des versions de [phononNVDA sur GitHub](https://github.com/OnjLouis/phononNVDA), ouvrez-le et validez l'installation dans NVDA.
2. **Activer le synthétiseur :** Appuyez sur `NVDA + Ctrl + S` pour ouvrir la liste des synthétiseurs, puis sélectionnez **Phonon**. L'extension intègre déjà 107 voix prêtes à l'emploi en 5 langues (dont le français), et permet de télécharger 10 langues supplémentaires.
3. **Ajouter votre propre fichier `.safetensors` :**
   * Ouvrez les **Préférences de NVDA** (`NVDA + N`, puis *Préférences*, puis *Paramètres*).
   * Dans la liste des catégories, descendez jusqu'à **Phonon**.
   * Activez le bouton **Gérer les voix importées** (*Manage imported voices*), puis **Ajouter une voix** (*Add voice*).
   * Sélectionnez votre fichier `.safetensors` dans l'explorateur de fichiers Windows standard.
   * Choisissez la langue parlée (par exemple *Français*), saisissez un nom personnalisé pour cette voix, écoutez l'aperçu audio si vous le souhaitez, puis validez.
4. **Utiliser la voix :** Votre voix importée apparaît immédiatement dans la liste des voix de NVDA (accessible via `NVDA + Ctrl + V`) au même titre que les voix intégrées, et reste enregistrée localement dans votre profil NVDA.

### 2. Compatibilité avec JAWS et autres logiciels Windows (via SAPI 5)

**JAWS** ne dispose pas encore d'un pilote natif dédié à Phonon, mais il prend en charge tous les synthétiseurs installés au format standard **Microsoft SAPI 5** :

* **Utilitaire passerelle SAPI 5 (`Phonon SAPI`) :** Proposé dans le même écosystème logiciel d'André Louis, l'utilitaire Windows [Phonon SAPI sur GitHub](https://github.com/OnjLouis/phononSAPI) (téléchargeable directement depuis sa [page des versions Phonon SAPI](https://github.com/OnjLouis/phononSAPI/releases/latest)) transforme les voix Phonon et vos fichiers `.safetensors` en voix système **SAPI 5** utilisables par n'importe quelle application Windows.
* **Utilisation dans JAWS :** Une fois l'utilitaire installé et votre fichier `.safetensors` ajouté via son gestionnaire graphique, ouvrez le **Centre des paramètres de JAWS** (ou la boîte de dialogue de sélection de profil vocal), choisissez le synthétiseur **SAPI 5**, puis sélectionnez simplement le nom de votre voix Phonon dans la liste déroulante.