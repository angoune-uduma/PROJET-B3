FROM node:18

# Dossier de travail dans le conteneur
WORKDIR /app

# Copie des fichiers de dépendances d'abord pour le cache Docker
COPY package*.json ./

# Installation des dépendances
RUN npm install

# Copie du reste des fichiers sources
COPY . .

# Le backend écoute sur le port 5050
EXPOSE 5050

# Ajout d’un volume pour éviter que node_modules du host ne casse tout
VOLUME ["/app/node_modules"]

# Commande de démarrage du backend
CMD ["node", "server.js"]