# 📚 GestSIS Documentation

Documentation officielle de **GestSIS** - Plateforme de gestion des Services d'Incendie et de Secours

[![Deploy](https://github.com/GestSIS/GestSIS_Doc/actions/workflows/main.yml/badge.svg)](https://github.com/GestSIS/GestSIS_Doc/actions/workflows/main.yml)
[![VitePress](https://img.shields.io/badge/VitePress-1.6-646CFF)](https://vitepress.dev)

> 🌐 **[Accéder à la documentation](https://doc.gestsis.ch)** | **[GestSIS App](https://gestsis.ch)**

---

## 📖 À propos

Cette documentation fournit des guides complets pour l'utilisation de GestSIS, couvrant :

- 🔐 **Authentification et gestion des utilisateurs**
- 👥 **Gestion des effectifs et sapeurs**
- 📅 **Cours, formations et exercices**
- 🚒 **Matériel et interventions**
- 📊 **Statistiques et rapports**
- 💬 **SMS et publipostage**
- 🔌 **APIs et intégrations**

## 🚀 Démarrage rapide

### Prérequis

- [Node.js](https://nodejs.org/) (v26)
- [pnpm](https://pnpm.io/) (v12, `npm install -g pnpm` ; la version exacte est prise dans `packageManager`)

### Installation

```bash
# Cloner le repository
git clone https://github.com/GestSIS/GestSIS_Doc.git
cd GestSIS_Doc

# Installer les dépendances
pnpm install

# Lancer le serveur de développement
pnpm dev --port 8081
```

La documentation sera accessible sur **http://localhost:8081**

## 🛠️ Développement

### Structure du projet

```
.vitepress/               # Configuration, menu et styles
src/
├── index.md              # Page d'accueil
├── apis/                 # Documentation API
│   ├── api.md
│   └── auth.md
├── guides/               # Guides utilisateur
│   ├── absence.md
│   ├── comptabilite.md
│   ├── cours.md
│   └── ...
└── images/               # Ressources images
```

### Commandes disponibles

```bash
# Démarrer le serveur local
pnpm dev --port 8081

# Build de production dans .vitepress/dist (signale les liens morts)
pnpm build

# Prévisualiser le build
pnpm preview
```

### Ajouter une nouvelle page

1. Créer un fichier `.md` dans le dossier approprié (`guides/`, `apis/`, etc.)
2. Ajouter l'en-tête, à partir duquel le menu est construit (`order` le plus élevé en premier) :
   ```yaml
   ---
   label: Titre dans le menu
   icon: 📋
   order: 50
   ---
   ```
3. Rédiger le contenu en Markdown, en commençant par un titre `# Titre de la page`
4. Redémarrer le serveur de développement si l'en-tête a changé : le menu n'est lu qu'au démarrage
5. Commiter et pusher sur `main` pour déployer

Chaque dossier forme un groupe du menu. Son `index.md` ne contient que l'en-tête (`label`, `order`) et ne génère pas de page.

### Conventions de rédaction

- **Liens entre pages** : absolus et terminés par `/`, par exemple `[Sapeur](/guides/sapeur/)`. Les ancres s'écrivent sans accent : `/guides/comptabilite/#creation-de-decomptes`.
- **Boutons de l'application** : `<kbd>Ajouter</kbd>`
- **Statuts** : `<Badge type="info|tip|warning|danger" text="Actif" />`
- **Encadrés** : `::: info`, `::: warning` ou `::: danger`, suivi d'un titre facultatif et fermé par `:::`

## 🔄 Déploiement

Le déploiement est automatique via **GitHub Actions** :

- ✅ Push sur `main` → Build automatique
- 🚀 Déploiement sur `doc.gestsis.ch` via SSH/rsync
- 🔔 Notifications en cas d'erreur

Voir [.github/workflows/main.yml](.github/workflows/main.yml) pour la configuration.

## 📝 Contribuer

Les contributions sont les bienvenues ! Pour contribuer :

1. Fork le projet
2. Créer une branche (`git checkout -b feature/amelioration`)
3. Commiter les changements (`git commit -m 'Ajout guide XYZ'`)
4. Pusher la branche (`git push origin feature/amelioration`)
5. Ouvrir une Pull Request

### Guidelines

- Utiliser un français clair et accessible
- Inclure des captures d'écran si pertinent
- Tester localement avant de commiter
- Suivre la structure existante

## 🔗 Liens utiles

- 🌐 [GestSIS Application](https://gestsis.ch)
- 📚 [Documentation](https://doc.gestsis.ch)
- 🐛 [Signaler un problème](https://github.com/your-org/gestsis-doc/issues)
- 📧 Support : support@gestsis.ch

## 📄 Licence

Ce projet est sous licence **GNU AGPLv3**. Voir [LICENSE.md](LICENSE.md) pour plus de détails.
