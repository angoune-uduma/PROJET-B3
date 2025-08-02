# 🚀 SUPCHAT – Plateforme de communication interne

SUPCHAT est une application collaborative web & mobile développée pour permettre aux équipes d’une entreprise de communiquer en temps réel via des canaux, des workspaces et une messagerie directe.

---

## 📁 Structure du projet

```
SUPCHAT/
├── backend/             # API REST Express (Node.js + MongoDB)
├── frontend/            # Application web (React + Vite)
├── docker-compose.yml   # Lancement multi-services avec Docker
├── README.md
└── .env.example         # Variables d'environnement à dupliquer
```

---

## 🧰 Technologies

- **Frontend** : React.js (Vite, Zustand, TailwindCSS, Axios, Socket.io)
- **Backend** : Node.js + Express.js, MongoDB, JWT, OAuth2 (Google, GitHub), Socket.io
- **Base de données** : MongoDB
- **Containérisation** : Docker + Docker Compose

---

## 🚀 Démarrage rapide (avec Docker)

### 1. Cloner le projet

```bash
git clone <url_du_projet>
cd SUPCHAT
```

### 2. Créer le fichier `.env` pour le backend

Copier le fichier exemple et **remplir avec vos propres identifiants** :

```bash
cp backend/.env.example backend/.env
```

> Voir [section suivante](#🔐-configuration-des-variables-denvironnement) pour savoir où trouver les clés.

### 3. Lancer les services

```bash
docker-compose up --build
```

Ce sera accessible à :

- Frontend : [http://localhost:3000](http://localhost:3000)
- Backend API : [http://localhost:5050](http://localhost:5050)

---

## 🔐 Configuration des variables d’environnement

### backend/.env

Exemple à adapter :

```env
PORT=5050
MONGO_URI=mongodb://mongo:27017/supchat
JWT_SECRET=your_jwt_secret
SESSION_SECRET=your_session_secret

GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret

GITHUB_CLIENT_ID=your_github_client_id
GITHUB_CLIENT_SECRET=your_github_client_secret
```

### Comment obtenir ces clés ?

| Variable           | Où la générer ?                        |
| ------------------ | -------------------------------------- |
| `GOOGLE_CLIENT_ID` | Google Cloud Console → OAuth 2.0       |
| `GITHUB_CLIENT_ID` | GitHub Developer Settings → OAuth Apps |

---

## 📂 Dossiers importants

### `/backend`

- `server.js` : point d’entrée de l’API Express
- `config/` : fichiers de configuration (connexion MongoDB, JWT, etc.)
- `middleware/` : middlewares Express (auth, erreurs, etc.)
- `models/` : schémas Mongoose (utilisateurs, messages, etc.)
- `routes/` : toutes les routes de l’API REST (auth, users, messages, workspaces…)
- `uploads/` : fichiers reçus par l’API (images, documents…)
- `utils/` : fonctions utilitaires (hashage, envoi d’e-mail, etc.)
- `.env.example` : modèle de fichier d’environnement à dupliquer
- `Dockerfile` : image Docker pour l’API
- `tmp`: pour l'exportation de données json( il se crée automatiquement)

### `/frontend`

- `src/` : tout le code source React (pages, composants, hooks)
- `hooks/` : custom hooks React (auth, données, UI…)
- `public/` : fichiers statiques (favicon, index.html)
- `index.html` : fichier principal HTML pour Vite
- `logo.webp` : logo principal
- `vite.config.js` : config du serveur Vite
- `tailwind.config.js` / `postcss.config.js` : configuration CSS
- `.env` ou `.env.example` : contient `VITE_API_URL`
- `Dockerfile` : image Docker pour le frontend
- `tmp`: pour l'exportation des données json

### À la racine

- `docker-compose.yml` : orchestration Docker (backend, frontend, MongoDB)
- `README.md` : documentation technique

---

### 📂 Dossier temporaire `/tmp`

Lors de l'exportation des données utilisateur (ou des historiques de conversation) en JSON, l'application génère automatiquement un dossier temporaire appelé :

```
/tmp/
```

Ce dossier est utilisé pour :

- Stocker les fichiers JSON générés à la volée
- Permettre leur téléchargement via le frontend
- Éviter de stocker durablement des données sensibles côté serveur

> ⚠️ Ce dossier est ignoré via `.gitignore` pour ne pas être versionné ni inclus dans le rendu. Il est **vidé après utilisation** ou à la fermeture du processus serveur.

---

## ⚙️ Commandes utiles

### Pour reconstruire uniquement un service :

```bash
docker-compose build frontend
docker-compose restart frontend
```

### Pour voir les logs :

```bash
docker-compose logs backend
docker-compose logs frontend
```

### Pour arrêter tout :

```bash
docker-compose down
```

---

## 📸 Captures et documentation

Voir le dossier `docs/` pour :

- Schéma de la base de données
- Diagrammes UML
- Captures d’écran de l’interface

---

## 🛡️ Sécurité

- **Aucun secret réel n'est partagé dans les fichiers rendus**
- Les mots de passe sont **hachés avec bcrypt**
- Le JWT protège les routes privées
- Les fichiers envoyés sont stockés dans `uploads/` (avec vérification côté backend)
- Les exports de données passent par un dossier temporaire sécurisé `/tmp/`

---

## ✍️ Auteurs

- Réalisé par : IDIKA Lionnel & BURLURAUX Jeffrey
- Projet académique réalisé dans le cadre du 3PROJ (SUPCHAT)

---

## 📝 Licence

Ce projet est un projet étudiant. Toute utilisation extérieure nécessite une autorisation.
