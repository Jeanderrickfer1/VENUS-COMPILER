# 🪐 Venus Compiler

**Venus Compiler** est un système de compilation Android basé sur le cloud, conçu pour envoyer des fichiers sources depuis une interface web légère (`index.html`), déclencher un build Gradle automatisé via **GitHub Actions**, et récupérer un fichier `.apk` compilé sans avoir besoin d'un environnement de développement Android lourd sur son appareil.

---

## 1. Vue d'ensemble de l'architecture

Le projet repose sur trois briques complémentaires :

1. **Interface Web (`index.html`)** :
   - Permet de renseigner l'utilisateur GitHub, le nom du dépôt (`venus-compiler`) et un *Personal Access Token* (avec les droits `repo` et `workflow`).
   - Détecte automatiquement l'emplacement cible des fichiers importés (`AndroidManifest.xml`, fichiers `.kt`, fichiers de ressources `.xml`, etc.).
   - Envoie les fichiers vers l'API GitHub (`PUT /repos/{owner}/{repo}/contents/{path}`), en récupérant le `sha` si le fichier existe déjà afin de le mettre à jour proprement.
2. **Hébergement de l'interface (Cloudflare Pages)** :
   - Sert la page `index.html` sous forme de site statique (URL en `*.pages.dev`), à distinguer d'un Cloudflare Worker (`*.workers.dev`) destiné à l'exécution de scripts backend.
3. **Moteur de compilation (GitHub Actions + Gradle)** :
   - Déclenché sur un `push` (notamment sur la branche `main`) ou manuellement (`workflow_dispatch`).
   - Installe Java 17 et Gradle sur un runner `ubuntu-latest`, exécute `gradle assembleDebug`, puis publie l'APK généré en tant qu'artefact téléchargeable (`app-debug`).

---

## 2. Arborescence du projet

Voici la structure attendue dans le dépôt GitHub :

```text
venus-compiler/
├── .github/
│   └── workflows/
│       └── build_apk.yml          # Workflow GitHub Actions de compilation Android
├── app/
│   ├── build.gradle.kts           # Configuration du module Android (SDK, dépendances, package)
│   └── src/
│       └── main/
│           ├── AndroidManifest.xml
│           └── java/
│               └── com/
│                   └── jeanderrickdefercitegetse/
│                       └── venus/
│                           └── MainActivity.kt
├── build.gradle.kts               # Configuration Gradle racine (plugins)
├── settings.gradle.kts            # Dépôts Gradle et inclusion du module :app
├── index.html                     # Interface web Venus Compiler
└── README.md                      # Documentation du projet
