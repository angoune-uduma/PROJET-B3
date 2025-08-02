FROM node:18

# Crée un dossier de travail
WORKDIR /app

# Copie les fichiers package.json et package-lock.json
COPY package*.json ./

# Installe les dépendances (dans le conteneur)
RUN npm install

# Copie le reste du code source
COPY . .

# Expose le port utilisé par Vite (3000 par défaut)
EXPOSE 3000

# Empêche les problèmes de compatibilité liés à node_modules montés du host
VOLUME ["/app/node_modules"]

# Lance Vite en mode dev avec accès depuis le réseau (nécessaire pour Docker)
CMD ["npm", "run", "dev", "--", "--host"]