# Learning NGINX

Projet éducatif pour apprendre les bases de NGINX : servir des fichiers statiques, gérer plusieurs routes, et faire du reverse proxy vers un serveur Node.js.

## Structure du projet

```
learning-nginx/
├── index.html          # Page d'accueil servie par NGINX
├── style.css           # Feuille de style globale
├── fruits/
│   └── index.html      # Page listant des fruits
├── vegetables/
│   └── veggies.html    # Page listant des légumes
└── server/
    ├── index.js        # Serveur Express (port 7777)
    ├── dockerfile      # Image Docker pour le serveur Node
    └── package.json
```

## Concepts abordés

- Servir des fichiers statiques avec NGINX
- Configurer des routes vers différents répertoires
- Reverse proxy NGINX vers un serveur Node.js/Express

## Serveur Node.js

Le dossier `server/` contient un serveur Express minimal qui expose une route `GET /` sur le port **7777**.

### Lancer le serveur

```bash
cd server
npm install
npm start
```

### Avec Docker

```bash
cd server
docker build -t learning-nginx-server .
docker run -p 7777:7777 learning-nginx-server
```
