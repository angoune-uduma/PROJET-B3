# 📱 SUPCHAT – Application mobile React Native (Expo)

SUPCHAT est une application collaborative web & mobile développée pour permettre aux équipes d’une entreprise de communiquer en temps réel via des canaux, des workspaces et une messagerie directe.

Cette version est celle de l'application **mobile**, construite avec **React Native + Expo**.

---

## 📁 Structure du projet

```
mobile/
├── components/         # Composants réutilisables
├── screens/            # Écrans de navigation (Dashboard, Chat, etc.)
├── context/            # Gestion d’état global (authentification, thème…)
├── services/           # API REST (Axios)
├── utils/              # Fonctions utilitaires
├── assets/             # Images, logos
├── App.js              # Point d’entrée principal
├── index.js            # Point de montage de l’application
├── socket.js           # Connexion Socket.IO
├── config.js           # Définition de l'API_URL (à modifier selon le réseau)
├── .env.example        # Variables d’environnement à dupliquer
└── package.json        # Dépendances et scripts
```

---

## 🧰 Technologies

- **React Native + Expo**
- **Socket.IO** pour les messages en temps réel
- **Axios** pour communiquer avec l’API
- **React Navigation** pour la navigation mobile
- **Zustand** pour la gestion d’état
- **DocumentPicker / ImagePicker** pour le partage de fichiers

---

## 🚀 Démarrage rapide (avec Expo)

### 1. Lancer le backend (obligatoire)

Avant de lancer l'application mobile, vous devez **absolument lancer le backend**. Deux options :

#### Avec Docker (recommandé)

Depuis la racine du projet SUPCHAT :

```bash
docker-compose up --build
```

#### Ou manuellement (si pas de Docker)

Depuis le dossier `backend/` :

```bash
npm install
node server.js
```

> Le backend doit tourner sur le port `5050` pour que l’application mobile puisse communiquer avec l’API.

---

### 2. Cloner et naviguer dans l'application mobile

```bash
git clone <url_du_projet>
cd mobile
npm install
```

---

### 3. Configurer l’URL de l’API

Dans `config.js`, remplace `API_URL` par l’adresse locale de ton PC :

```js
export const API_URL = "http://192.168.X.X:5050";
```

> ⚠️ Le téléphone et le backend **doivent être sur le même réseau local Wi-Fi**  
> (ou utiliser `10.0.2.2` si tu es sur un émulateur Android).

---

### 4. Configurer les variables d’environnement

Créer un fichier `.env` à partir du modèle fourni :

```bash
cp .env.example .env
```

---

### 5. Lancer l’application mobile

```bash
npx expo start
```

Scannez le QR Code avec l'application **Expo Go** (disponible sur Android et iOS).

---

## 🔐 Configuration des variables d’environnement

### mobile/.env

Exemple :

```env
PORT=5050
MONGO_URI=mongodb://localhost:27017/supchat
JWT_SECRET=your_jwt_secret
SESSION_SECRET=your_session_secret

GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret

GITHUB_CLIENT_ID=your_github_client_id
GITHUB_CLIENT_SECRET=your_github_client_secret
```

---

## 📂 Dossiers importants

- `components/` : composants UI réutilisables
- `screens/` : pages principales (Dashboard, Chat, Profil…)
- `context/` : thème, auth, configuration globale
- `services/` : fonctions d'appel d’API via Axios
- `utils/` : helpers divers (formatage date, etc.)
- `assets/` : logos, images

---

## ⚙️ Commandes utiles

```bash
npx expo start         # Démarrer en mode développement
npm install            # Installer les dépendances
cp .env.example .env   # Créer votre fichier .env local
```

---

## 📸 Captures et documentation

Voir le dossier `docs/` pour :

- Captures d’écrans de l’interface mobile
- Schémas de navigation
- Fonctionnalités disponibles

---

## 🛡️ Sécurité

- **Aucun secret réel n'est partagé dans les fichiers rendus**
- Les tokens et identifiants sont gérés via `.env` local
- Les communications utilisent HTTPS côté API

---

## ✍️ Auteurs

- Réalisé par : IDIKA Lionnel & BURLURAUX Jeffrey
- Projet académique réalisé dans le cadre du 3PROJ (SUPCHAT)

---

## 📝 Licence

Ce projet est un projet étudiant. Toute utilisation extérieure nécessite une autorisation.
