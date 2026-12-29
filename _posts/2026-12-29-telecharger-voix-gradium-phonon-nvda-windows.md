---
title: "Télécharger et classer automatiquement les 165 voix Gradium Phonon sous Windows (accessible avec NVDA)"
permalink: "/telecharger-voix-gradium-phonon-nvda-windows/"
layout: post
author: BlindHelp
---

<footer>Publié le Mardi 29 Décembre 2026</footer>


# Télécharger et classer automatiquement toutes les voix Gradium Phonon sous Windows (accessible avec NVDA)

Le dépôt officiel [Gradium Phonon sur Hugging Face](https://huggingface.co) propose 165 voix multilingues au format `.safetensors` ainsi que leurs extraits audio de démonstration au format `.ogg`. Cependant, sur le site web, les fichiers `.safetensors` portent uniquement un identifiant aléatoire à 16 caractères et les extraits audio sont répartis dans de nombreux sous-dossiers, ce qui rend le téléchargement manuel fastidieux avec un lecteur d'écran.

Pour simplifier cette tâche sans avoir besoin d'installer Python ni de maîtriser la programmation, voici **deux scripts Batch (`.bat`)** conçus avec l'aide d'une intelligence artificielle. Ils utilisent uniquement les outils déjà intégrés à Windows (PowerShell et `curl`), affichent une progression lisible en temps réel par **NVDA** et rangent automatiquement tous les fichiers par langue, genre et prénom.

---

## Prérequis et mode d'emploi

1. Créez un nouveau dossier vide sur votre ordinateur (par exemple `Phonon_Voix` dans vos `Documents`).
2. Copiez le premier script ci-dessous, collez-le dans le **Bloc-notes** de Windows et enregistrez-le dans ce dossier sous le nom `1_telecharger_voix.bat`.
3. Faites de même avec le second script et enregistrez-le au même endroit sous le nom `2_telecharger_audio.bat`.
4. Lancez d'abord `1_telecharger_voix.bat` en appuyant sur **Entrée**, attendez le message « Terminé », puis lancez `2_telecharger_audio.bat`.

*Astuce : Si le téléchargement est interrompu, relancez simplement le script. Il ignorera les fichiers déjà présents et reprendra là où il s'était arrêté.*

---

## Script 1 : Télécharger et renommer les 165 voix (`.safetensors`)

Ce premier script lit le catalogue officiel (`voices.jsonl`), télécharge chaque modèle de voix et le classe dans un sous-dossier par langue (`fr-fr`, `en-us`, etc.) sous la forme : `Langue_Genre_Prenom_Identifiant.safetensors`.

<button type="button" aria-label="Copier le code du script 1 pour les voix safetensors" onclick="navigator.clipboard.writeText(this.parentElement.nextElementSibling.innerText); this.innerText='Code copié !';">Copier le script 1 (voix .safetensors)</button>

```bat
<# :
@echo off
chcp 65001 >nul
title Telechargement des voix Gradium Phonon
powershell -NoProfile -ExecutionPolicy Bypass -Command "Invoke-Expression (Get-Content -LiteralPath '%~f0' -Raw)"
echo.
echo ========================================================
echo Termine !
echo ========================================================
pause
exit /b
#>

\(ErrorActionPreference = 'Continue'\)ProgressPreference = 'SilentlyContinue'

\$h = 'https://' + 'huggingface.co'
\(repo = 'gradium/phonon-voices'\)base = h + '/' + repo + '/resolve/main/'

New-Item -ItemType Directory -Force -Path 'voix_safetensors' | Out-Null

Write-Host '1. Telechargement du catalogue voices.jsonl...'
\$jsonlPath = 'voices.jsonl'
urlJsonl = base + 'voices.jsonl'
curl.exe -s -L -o jsonlPath urlJsonl

if (-not (Test-Path jsonlPath) -or (Get-Item jsonlPath).Length -lt 100) {
    Write-Host 'ERREUR : Impossible de telecharger voices.jsonl. Verifiez votre connexion Internet.'
    exit 1
}

\$lignes = Get-Content -Path \(jsonlPath -Encoding UTF8 \vert{} Where-Object {\)_.Trim() -ne '' }
total = lignes.Count
Write-Host "Catalogue charge : \$total voix trouvees."

\$i = 0
foreach (ligne in lignes) {
    \(i++\)d = \(ligne \vert{} ConvertFrom-Json\)id = ''
    \(nom = ''\)lang = ''
    \(genre = ''\)safeRel = ''

    foreach (p in d.PSObject.Properties) {
        k = p.Name.ToLower()
        \(v = [string]\)p.Value
        if (\$k -in @('id','voice_id','code')) { id = v }
        elseif (\$k -in @('name','voice','title')) { nom = v }
        elseif (\$k -in @('locale','language','lang')) { lang = v }
        elseif (\$k -in @('gender','category','role')) { genre = v }
        elseif (\$v -like '*.safetensors') { safeRel = v.TrimStart('/') }
    }

    if (-not id -and safeRel) { \(id = [System.IO.Path]::GetFileNameWithoutExtension(\)safeRel) }
    if (-not lang) lang = 'inconnu' }
    if (-not genre) genre = 'voix' }
    if (-not \$nom) { nom = id }

    nomPropre = (nom -replace '[\\/:*?"<>|]', '_')
    \$fichierBase = "\({lang}_\){genre}_\({nomPropre}_\){id}"
    Write-Host "[\$i / \(total]\)fichierBase"

    \$dirSafe = "voix_safetensors\$lang"
    New-Item -ItemType Directory -Force -Path \$dirSafe | Out-Null
    destSafe = "dirSafe\$fichierBase.safetensors"

    if (-not (Test-Path \$destSafe)) {
        if (-not \$safeRel) { safeRel = "voices/id.safetensors" }
        \$urlSafe = base + safeRel
        curl.exe -s -L -o destSafe urlSafe
    }
}
```

---

## Script 2 : Télécharger les extraits audio de démonstration (`.ogg`)

Une fois le premier script terminé, lancez celui-ci dans le **même dossier**. Il interroge l'API de Hugging Face, retrouve l'extrait audio `.ogg` correspondant à chacune des 165 voix déjà téléchargées et le range dans `extraits_ogg` avec exactement la même arborescence et les mêmes noms de fichiers pour faciliter l'écoute.

<button type="button" aria-label="Copier le code du script 2 pour les extraits audio ogg" onclick="navigator.clipboard.writeText(this.parentElement.nextElementSibling.innerText); this.innerText='Code copié !';">Copier le script 2 (extraits audio .ogg)</button>

```bat
<# :
@echo off
chcp 65001 >nul
title Telechargement des extraits audio (.ogg) Gradium Phonon
powershell -NoProfile -ExecutionPolicy Bypass -Command "Invoke-Expression (Get-Content -LiteralPath '%~f0' -Raw)"
echo.
echo ========================================================
echo Telechargement des extraits audio termine !
echo ========================================================
pause
exit /b
#>

\(ErrorActionPreference = 'Continue'\)ProgressPreference = 'SilentlyContinue'

\$h = 'https://' + 'huggingface.co'
\(repo = 'gradium/phonon-voices'\)base = h + '/' + repo + '/resolve/main/'

Write-Host '1. Recherche des extraits audio sur Hugging Face (patienter 10 secondes)...'
\$apiUrl = h + '/api/models/' + repo + '/tree/main/samples?recursive=true'
fichiers = Invoke-RestMethod -Uri apiUrl

\$indexOgg = @{}
foreach (f in fichiers) {
    if (\$f.path -like '*.ogg') {
        if (\$f.path -like 'samples/40m/*' -or -not (\(f.path -match '^samples/\d+m/')) {\)indexOgg[\(f.path] =\)true
        }
    }
}
foreach (f in fichiers) {
    if (\(f.path -like '*.ogg') {\)indexOgg[\(f.path] =\)true
    }
}
listeOgg = indexOgg.Keys

Write-Host '2. Association avec vos 165 voix deja classees...'
\$mesVoix = Get-ChildItem -Path 'voix_safetensors' -Recurse -Filter '*.safetensors'
total = mesVoix.Count
\$i = 0

foreach (\$v in \(mesVoix) {\)i++
    lang = v.Directory.Name
    nomComplet = v.BaseName
    id = (nomComplet -split '_')[-1]

    trouve = listeOgg | Where-Object { \(_ -like "*\)id.ogg" } | Select-Object -First 1

    if (\(trouve) {\)dirOgg = "extraits_ogg\$lang"
        New-Item -ItemType Directory -Force -Path \$dirOgg | Out-Null
        destOgg = "dirOgg\$nomComplet.ogg"
        Write-Host "[\$i / \(total]\)nomComplet.ogg"
        if (-not (Test-Path \(destOgg)) {\)urlOgg = base + trouve
            curl.exe -s -L -o destOgg urlOgg
        }
    } else {
        Write-Host "[\$i / \(total] Aucun extrait trouve pour\)nomComplet"
    }
}
```

---

*Note : Ces deux scripts ont été générés avec l'assistance d'une intelligence artificielle afin d'offrir une solution autonome, sans installation requise et pleinement utilisable au clavier avec un lecteur d'écran.*
