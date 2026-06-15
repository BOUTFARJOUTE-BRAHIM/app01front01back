# 📚 Bibliothèque IT

Application web de bibliothèque numérique spécialisée en technologies de l'information.

## 🏗️ Architecture

```
projetfrontback/
├── frontend/          # React + Vite (Port 5173)
│   ├── src/
│   │   ├── components/   # Composants réutilisables
│   │   ├── pages/        # Pages de l'application
│   │   ├── services/     # Service API
│   │   ├── App.jsx       # Composant principal
│   │   ├── main.jsx      # Point d'entrée React
│   │   └── index.css     # Styles globaux
│   ├── .env.example
│   └── package.json
│
├── backend/           # Node.js + Express (Port 5000)
│   ├── data/             # Données JSON
│   │   ├── books.json
│   │   ├── categories.json
│   │   └── contacts.json
│   ├── routes/           # Routes API
│   │   ├── books.js
│   │   ├── categories.js
│   │   ├── contact.js
│   │   └── stats.js
│   ├── server.js         # Point d'entrée serveur
│   ├── .env.example
│   └── package.json
│
└── README.md
```

## 🚀 Installation

### Prérequis
- Node.js (v18 ou supérieur)
- npm (v9 ou supérieur)

### 1. Cloner le projet
```bash
git clone <url-du-repo>
cd projetfrontback
```

### 2. Backend
```bash
cd backend
cp .env.example .env    # Copier les variables d'environnement
npm install             # Installer les dépendances
npm run dev             # Démarrer en mode développement (port 5000)
```

### 3. Frontend
```bash
cd frontend
cp .env.example .env    # Copier les variables d'environnement
npm install             # Installer les dépendances
npm run dev             # Démarrer en mode développement (port 5173)
```

### 4. Accéder à l'application
- Frontend : http://localhost:5173
- Backend API : http://localhost:5000/api

## 📡 API REST

| Méthode | Endpoint          | Description                    |
|---------|-------------------|--------------------------------|
| GET     | /api/health       | Statut du serveur              |
| GET     | /api/version      | Version de l'application       |
| GET     | /api/books        | Liste de tous les livres       |
| GET     | /api/books/:id    | Détail d'un livre              |
| GET     | /api/categories   | Liste des catégories           |
| GET     | /api/stats        | Statistiques de la bibliothèque|
| POST    | /api/contact      | Envoyer un message de contact  |

### Filtres disponibles pour GET /api/books
- `?category=DevOps` - Filtrer par catégorie
- `?search=react` - Rechercher par titre, auteur ou description
- `?available=true` - Filtrer par disponibilité

## 📖 Pages

1. **Accueil** — Hero section, statistiques, catégories et livres à la une
2. **Catalogue** — Liste complète avec recherche et filtres par catégorie
3. **Détail du livre** — Informations complètes, métadonnées et livres similaires
4. **À propos** — Mission, fonctionnalités, stack technique et architecture
5. **Contact** — Formulaire de contact avec validation

## 📦 Catégories

- 🔄 DevOps
- ☁️ Cloud
- 🌐 Réseau
- 🔒 Cybersécurité
- 💻 Développement Web

## 🔐 Variables d'environnement

Les fichiers `.env` ne sont jamais commités. Utilisez les fichiers `.env.example` comme modèle.

### Backend (.env)
```
PORT=5000
NODE_ENV=development
FRONTEND_URL=http://localhost:5173
APP_NAME=Bibliotheque IT
API_VERSION=1.0.0
DATA_PATH=./data
```

### Frontend (.env)
```
VITE_API_URL=http://localhost:5000/api
VITE_APP_NAME=Bibliothèque IT
VITE_APP_VERSION=1.0.0
```

## 🛠️ Technologies

- **Frontend** : React 18, Vite 5, React Router 6, CSS Vanilla
- **Backend** : Node.js, Express 4, CORS, Morgan, dotenv
- **Données** : Fichiers JSON (pas de base de données)
- **Communication** : REST API avec JSON
