# Cartocodile

Quiz de géographie : reconnaissez un pays à son monument ou à sa capitale.

Projet réalisé en équipe de 3 à la Wild Code School.

**[Jouer en ligne](https://projet2-cartocodile-client.vercel.app)**

## Fonctionnalités

- Parties de 5 questions tirées au hasard, avec 4 réponses possibles
- Indice disponible à chaque question
- Fiche du pays après chaque réponse : drapeau, capitale, population...
- Anecdotes sur la page d'accueil

## Stack

- **Front** : React 18, TypeScript, Vite, Tailwind CSS
- **Back** : Node.js, Express

Les données du quiz sont des fichiers JSON servis avec le site (`client/public/data`). L'API Express d'origine, dans `server/`, expose les mêmes données.

## Lancer le projet

```bash
git clone https://github.com/DamBKZ/Projet2-Cartocodile.git
cd Projet2-Cartocodile
npm install
npm run dev:client
```

L'application est disponible sur http://localhost:3000.

Pour lancer aussi l'API, copiez `server/.env.sample` vers `server/.env`, puis utilisez `npm run dev`. Aucune base de données n'est nécessaire : l'avertissement de connexion au démarrage est sans conséquence.

## Mon rôle

Nous avons tous les trois travaillé sur l'ensemble du projet, du front au back.
