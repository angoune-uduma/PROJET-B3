# 💬 SUPCHAT - Plateforme de Communication Collaborative

[![Version](https://img.shields.io/badge/version-1.0.0-blue.svg)](https://github.com/angoune-uduma/PROJET-B3)
[![License](https://img.shields.io/badge/license-ISC-green.svg)](LICENSE)
[![Node.js](https://img.shields.io/badge/node.js-v18+-green.svg)](https://nodejs.org/)
[![React](https://img.shields.io/badge/react-18.2.0-blue.svg)](https://reactjs.org/)
[![React Native](https://img.shields.io/badge/react--native-0.79.2-purple.svg)](https://reactnative.dev/)

**SUPCHAT** est une plateforme de communication collaborative moderne conçue pour les équipes d'entreprise. Elle offre une communication en temps réel via des canaux organisés par workspace, une messagerie directe, et un partage de fichiers intuitif, disponible à la fois sur **web** et **mobile**.

## 🎯 Fonctionnalités principales

### 💻 Version Web

- ✅ **Workspaces** - Organisation par équipes/projets
- ✅ **Canaux publics/privés** - Communication thématique
- ✅ **Messagerie directe** - Conversations privées
- ✅ **Communication temps réel** - Messages instantanés avec Socket.IO
- ✅ **Authentification OAuth** - Connexion Google, GitHub
- ✅ **Partage de fichiers** - Documents, images
- ✅ **Mentions** - Notifications personnalisées
- ✅ **Interface responsive** - Design moderne avec TailwindCSS

### 📱 Version Mobile

- ✅ **Application native** - React Native + Expo
- ✅ **Synchronisation temps réel** - Même fonctionnalités que le web
- ✅ **Navigation optimisée** - Interface mobile intuitive
- ✅ **Notifications push** - Alertes en temps réel
- ✅ **Partage de fichiers mobile** - Documents, photos

## 🏗️ Architecture

```txt
PROJET-B3/
├── 📚 Documentation/           # Documentation technique et utilisateur
│   ├── Documentation-technique.pdf
│   └── Documentation-utilisateur.pdf
├── 🌐 Web/                     # Application Web
│   ├── frontend/               # React + Vite + TailwindCSS
│   ├── backend/                # Node.js + Express + MongoDB
│   └── docker-compose.yml      # Orchestration Docker
└── 📱 Mobile/                  # Application Mobile
    ├── mobile/                 # React Native + Expo
    └── backend/                # Backend dédié mobile
```

## 🛠️ Technologies

### Frontend Web

- **React 18.2** - Framework frontend moderne
- **Vite** - Build tool rapide
- **TailwindCSS** - Framework CSS utilitaire
- **Zustand** - Gestion d'état légère
- **Socket.IO Client** - Communication temps réel
- **Axios** - Client HTTP

### Backend

- **Node.js + Express** - Serveur API REST
- **MongoDB + Mongoose** - Base de données NoSQL
- **Socket.IO** - Communication bidirectionnelle temps réel
- **JWT** - Authentification par tokens
- **Passport.js** - Authentification OAuth (Google, GitHub, Facebook)
- **Multer** - Gestion d'upload de fichiers
- **bcrypt** - Hashage de mots de passe

### Mobile

- **React Native 0.79** - Framework mobile cross-platform
- **Expo** - Plateforme de développement
- **React Navigation** - Navigation mobile
- **Socket.IO Client** - Synchronisation temps réel
- **AsyncStorage** - Stockage local

### DevOps

- **Docker** - Conteneurisation
- **Docker Compose** - Orchestration multi-services

## 🚀 Installation et Démarrage

### Prérequis

- **Node.js** v18+
- **npm** ou **yarn**
- **Docker** et **Docker Compose** (recommandé)
- **MongoDB** (si pas Docker)

### 🌐 Démarrage Web avec Docker (Recommandé)

1. **Cloner le projet**

```bash
git clone https://github.com/angoune-uduma/PROJET-B3.git
cd PROJET-B3/Web
```

2. **Configurer les variables d'environnement**

```bash
cp backend/.env.example backend/.env
# Éditer backend/.env avec vos clés OAuth
```

3. **Lancer les services**

```bash
docker-compose up --build
```

4. **Accès aux services**

- 🌐 **Frontend**: <http://localhost:3000>
- 🔧 **Backend API**: <http://localhost:5050>
- 🗃️ **MongoDB**: localhost:27017

### 📱 Démarrage Mobile

1. **Naviguer dans le dossier mobile**

```bash
cd Mobile/mobile
npm install
```

2. **Configurer l'API URL**

```javascript
// Dans config.js
export const API_URL = "http://VOTRE_IP_LOCALE:5050";
```

3. **Lancer le backend mobile**

```bash
cd ../backend
npm install
npm run dev
```

4. **Lancer l'application Expo**

```bash
cd ../mobile
npm start
```

## 🔧 Configuration

### Variables d'environnement Backend

```env
# Serveur
PORT=5050

# Base de données
MONGO_URI=mongodb://mongo:27017/supchat

# Sécurité
JWT_SECRET=votre_jwt_secret_fort
SESSION_SECRET=votre_session_secret

# OAuth Google
GOOGLE_CLIENT_ID=votre_google_client_id
GOOGLE_CLIENT_SECRET=votre_google_client_secret

# OAuth GitHub
GITHUB_CLIENT_ID=votre_github_client_id
GITHUB_CLIENT_SECRET=votre_github_client_secret

# OAuth Facebook (optionnel)
FACEBOOK_CLIENT_ID=votre_facebook_client_id
FACEBOOK_CLIENT_SECRET=votre_facebook_client_secret
```

### Obtenir les clés OAuth

| Service | Console de développeur |
|---------|----------------------|
| 🔍 **Google** | [Google Cloud Console](https://console.cloud.google.com/) → APIs & Services → Credentials |
| 🐙 **GitHub** | [GitHub Developer Settings](https://github.com/settings/developers) → OAuth Apps |
| 📘 **Facebook** | [Facebook Developers](https://developers.facebook.com/) → My Apps |

## 📊 Modèles de données

### Utilisateur

```javascript
{
  _id: ObjectId,
  username: String,
  email: String,
  password: String, // Hashé
  avatar: String,
  workspaces: [ObjectId],
  isOnline: Boolean,
  createdAt: Date
}
```

### Workspace

```javascript
{
  _id: ObjectId,
  name: String,
  description: String,
  owner: ObjectId,
  members: [ObjectId],
  channels: [ObjectId],
  createdAt: Date
}
```

### Canal

```javascript
{
  _id: ObjectId,
  name: String,
  description: String,
  workspace: ObjectId,
  members: [ObjectId],
  isPrivate: Boolean,
  messages: [ObjectId],
  createdAt: Date
}
```

## 🔗 API Endpoints

### Authentification

```txt
POST   /api/auth/register     # Inscription
POST   /api/auth/login        # Connexion
GET    /api/auth/google       # OAuth Google
GET    /api/auth/github       # OAuth GitHub
POST   /api/auth/logout       # Déconnexion
```

### Workspaces

```txt
GET    /api/workspaces        # Liste des workspaces
POST   /api/workspaces        # Créer un workspace
GET    /api/workspaces/:id    # Détails d'un workspace
PUT    /api/workspaces/:id    # Modifier un workspace
DELETE /api/workspaces/:id    # Supprimer un workspace
```

### Canaux

```txt
GET    /api/channels/:workspaceId    # Canaux d'un workspace
POST   /api/channels                 # Créer un canal
GET    /api/channels/:id             # Messages d'un canal
PUT    /api/channels/:id             # Modifier un canal
DELETE /api/channels/:id             # Supprimer un canal
```

### Messages

```txt
GET    /api/messages/:channelId     # Messages d'un canal
POST   /api/messages               # Envoyer un message
PUT    /api/messages/:id           # Modifier un message
DELETE /api/messages/:id           # Supprimer un message
```

## 🎨 Captures d'écran

### 📷 Captures d'écran Web

![Dashboard Web](https://via.placeholder.com/800x400?text=Dashboard+Web)

### � Captures d'écran Mobile

![App Mobile](https://via.placeholder.com/300x600?text=App+Mobile)

## 🧪 Tests

```bash
# Tests backend
cd Web/backend
npm test

# Tests frontend
cd Web/frontend
npm test

# Tests mobile
cd Mobile/mobile
npm test
```

## 📋 Roadmap

- [ ] **v1.1** - Appels vidéo intégrés
- [ ] **v1.2** - Intégrations tierces (Slack, Discord)
- [ ] **v1.3** - Mode sombre complet
- [ ] **v1.4** - Notifications push avancées
- [ ] **v1.5** - Threads de conversation
- [ ] **v2.0** - IA pour résumés automatiques

## 🤝 Contribution

Les contributions sont les bienvenues ! Veuillez consulter notre [guide de contribution](CONTRIBUTING.md).

1. **Fork** le projet
2. **Créer** une branche feature (`git checkout -b feature/nouvelle-fonctionnalite`)
3. **Commit** vos changements (`git commit -m 'Ajouter nouvelle fonctionnalité'`)
4. **Push** vers la branche (`git push origin feature/nouvelle-fonctionnalite`)
5. **Créer** une Pull Request

## 📝 Licence

Ce projet est sous licence ISC. Voir le fichier [LICENSE](LICENSE) pour plus de détails.

## 👥 Équipe

- **Développeur Principal** - [@angoune-uduma](https://github.com/angoune-uduma)

## 📞 Support

Pour toute question ou problème :

- 🐛 **Issues** : [GitHub Issues](https://github.com/angoune-uduma/PROJET-B3/issues)
- 📧 **Email** : <support@supchat.com>
- 📚 **Documentation** : Consultez le dossier `Documentation/`

---

## ⭐ N'oubliez pas de mettre une étoile si ce projet vous a aidé

Made with ❤️ by [SUPCHAT Team](https://github.com/angoune-uduma)
