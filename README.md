#  Activité Pratique N°3 — Application Angular (L4N13BL14App)

> Application frontend moderne développée avec **Angular 19**, TypeScript et le Angular CLI.

---

##  Table des matières

- [Aperçu du projet](#aperçu-du-projet)
- [Technologies utilisées](#technologies-utilisées)
- [Prérequis](#prérequis)
- [Structure du projet](#structure-du-projet)
- [Installation](#installation)
- [Lancer l'application](#lancer-lapplication)
- [Scripts disponibles](#scripts-disponibles)
- [Build & Déploiement](#build--déploiement)
- [Tests](#tests)
- [Ressources utiles](#ressources-utiles)
- [Auteur](#auteur)

---

##  Aperçu du projet

**L4N13BL14App** est une application web SPA (*Single Page Application*) développée dans le cadre de l'**Activité Pratique N°3**. Elle repose entièrement sur le framework **Angular 19** avec TypeScript, et suit l'architecture moderne recommandée par Angular CLI.

Le projet utilise :
- Le **routing Angular** pour la navigation entre vues
- Les **formulaires Angular** (`@angular/forms`) pour la gestion des données utilisateur
- **RxJS** pour la programmation réactive
- **Karma + Jasmine** pour les tests unitaires

---

##  Technologies utilisées

| Technologie | Version | Rôle |
|---|---|---|
| Angular | ^19.2.0 | Framework SPA principal |
| TypeScript | ~5.7.2 | Langage de développement |
| Angular CLI | ^19.2.15 | Outillage de build, génération, serveur |
| @angular/router | ^19.2.0 | Navigation entre pages/composants |
| @angular/forms | ^19.2.0 | Gestion des formulaires (réactifs & template) |
| @angular/common | ^19.2.0 | Directives, pipes et utilitaires |
| RxJS | ~7.8.0 | Programmation réactive (Observables) |
| Zone.js | ~0.15.0 | Détection des changements Angular |
| Karma | ~6.4.0 | Lanceur de tests unitaires |
| Jasmine | ~5.6.0 | Framework de tests unitaires |
| karma-coverage | ~2.2.0 | Rapports de couverture de code |
| HTML / CSS | — | Vues et styles des composants |

---

##  Prérequis

Avant de démarrer, assurez-vous d'avoir installé :

- **Node.js 18+** — [Télécharger ici](https://nodejs.org/)
- **npm 9+** *(inclus avec Node.js)*
- **Angular CLI** (installation globale recommandée) :

```bash
npm install -g @angular/cli
```

Vérifier les versions installées :

```bash
node -v
npm -v
ng version
```

---

##  Structure du projet

```
ActivitePratiqueN3/
├── .vscode/                        # Configuration VS Code
├── public/                         # Assets publics (favicon, images…)
├── src/
│   ├── app/
│   │   ├── components/             # Composants Angular de l'application
│   │   ├── services/               # Services (appels HTTP, logique métier)
│   │   ├── models/                 # Interfaces et types TypeScript
│   │   ├── app.component.ts        # Composant racine
│   │   ├── app.component.html      # Template du composant racine
│   │   ├── app.component.css       # Styles du composant racine
│   │   ├── app.component.spec.ts   # Tests du composant racine
│   │   ├── app.routes.ts           # Configuration des routes
│   │   └── app.config.ts           # Configuration de l'application
│   ├── assets/                     # Ressources statiques (images, fichiers)
│   ├── index.html                  # Point d'entrée HTML
│   ├── main.ts                     # Bootstrap de l'application
│   └── styles.css                  # Styles globaux
├── .editorconfig                   # Configuration de l'éditeur
├── .gitignore                      # Fichiers ignorés par Git
├── angular.json                    # Configuration Angular CLI
├── package.json                    # Dépendances npm et scripts
├── package-lock.json               # Verrouillage des versions npm
├── tsconfig.json                   # Configuration TypeScript principale
├── tsconfig.app.json               # Config TypeScript pour l'application
└── tsconfig.spec.json              # Config TypeScript pour les tests
```

---

##  Installation

### 1. Cloner le dépôt

```bash
git clone https://github.com/GHIZLANETHR/ActivitePratiqueN3.git
cd ActivitePratiqueN3
```

### 2. Installer les dépendances

```bash
npm install
```

>  Cette commande télécharge toutes les dépendances listées dans `package.json` dans le dossier `node_modules/`.

---

##  Lancer l'application

### Serveur de développement

```bash
ng serve
```

ou via npm :

```bash
npm start
```

L'application sera accessible sur **http://localhost:4200/**.

>  Le serveur rechargera automatiquement la page à chaque modification de fichier source (*hot reload*).

### Spécifier un port personnalisé

```bash
ng serve --port 4300
```

### Ouvrir automatiquement dans le navigateur

```bash
ng serve --open
```

---

##  Scripts disponibles

| Commande | Description |
|---|---|
| `npm start` / `ng serve` | Lance le serveur de développement sur `localhost:4200` |
| `npm run build` / `ng build` | Compile l'application pour la production dans `dist/` |
| `npm run watch` | Compile en mode watch (développement) |
| `npm test` / `ng test` | Lance les tests unitaires avec Karma |
| `ng generate component nom` | Génère un nouveau composant |
| `ng generate service nom` | Génère un nouveau service |
| `ng generate --help` | Liste tous les schematics disponibles |

---

##  Build & Déploiement

### Build de production

```bash
ng build
```

Les fichiers compilés et optimisés seront générés dans le dossier `dist/l4-n13-bl14-app/`. Ce dossier peut être déployé sur n'importe quel serveur HTTP statique (Apache, Nginx, GitHub Pages, Vercel, Netlify…).

### Build en mode watch (développement)

```bash
npm run watch
```

Recompile automatiquement à chaque modification, utile pour travailler en tandem avec un backend.

### Déploiement sur GitHub Pages (exemple)

```bash
ng add @angular/fire        # ou utiliser gh-pages
ng build --base-href /ActivitePratiqueN3/
npx gh-pages -d dist/l4-n13-bl14-app
```

---

##  Tests

### Tests unitaires

Le projet utilise **Karma** comme lanceur et **Jasmine** comme framework de test.

```bash
ng test
```

Cela ouvre un navigateur Chrome et exécute les tests en mode watch. Les résultats s'affichent dans le terminal et dans le navigateur.

### Rapport de couverture de code

```bash
ng test --code-coverage
```

Le rapport HTML sera généré dans `coverage/`.

### Tests end-to-end (e2e)

```bash
ng e2e
```

>  Angular CLI ne fournit pas de framework e2e par défaut. Vous pouvez intégrer [Cypress](https://www.cypress.io/) ou [Playwright](https://playwright.dev/) selon vos besoins.

---

##  Fonctionnalités

-  **Routing** — Navigation entre les vues sans rechargement de page (SPA)
-  **Formulaires** — Gestion des données avec validation (Template-driven ou Reactive Forms)
-  **RxJS / Observables** — Gestion réactive des données et des événements
-  **Architecture modulaire** — Composants, services et modèles bien séparés
-  **Interface responsive** — Adaptée aux différentes tailles d'écran
-  **Tests unitaires** — Couverture avec Karma & Jasmine

---

##  Ressources utiles

- [Documentation Angular](https://angular.dev/)
- [Angular CLI — Référence des commandes](https://angular.dev/tools/cli)
- [Guide RxJS](https://rxjs.dev/)
- [TypeScript Documentation](https://www.typescriptlang.org/docs/)
- [Karma Test Runner](https://karma-runner.github.io/)
- [Jasmine Framework](https://jasmine.github.io/)

---

##  Auteur

**GHIZLANETHR**  
Étudiante — Activité Pratique N°3

- GitHub : [@GHIZLANETHR](https://github.com/GHIZLANETHR)

---

## 📄 Licence

Ce projet est réalisé dans un cadre académique. Tous droits réservés.
