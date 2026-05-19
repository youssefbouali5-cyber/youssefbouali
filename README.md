# Mini-Projet 1 : Application de Gestion de Tâches CRUD avec React.js

Réalisé par : **Mlle. Taha Janan Hala**

## Description

Cette application web permet de gérer une liste de tâches avec les opérations CRUD :
création, affichage, modification et suppression. Le front-end est développé avec
React.js et Vite, tandis que les données sont servies par json-server à partir du
fichier `db.json`.

## Technologies utilisées

- React.js
- Vite
- React Router
- Axios
- json-server
- concurrently
- CSS moderne et responsive

## Installation

```bash
npm install
```

## Lancement du front-end

```bash
npm run dev
```

Le front-end est accessible sur :

```text
http://localhost:5173
```

## Lancement du json-server

```bash
npm run server
```

L'API est accessible sur :

```text
http://localhost:3001/tasks
```

## Lancement du front-end et du back-end ensemble

```bash
npm run start:all
```

## Fonctionnalités réalisées

- Affichage de la liste des tâches sur la page d'accueil `/`
- Ajout d'une nouvelle tâche depuis `/ajouter`
- Modification d'une tâche depuis `/modifier/:id`
- Suppression d'une tâche avec confirmation
- Validation simple du formulaire :
  - le titre est obligatoire
  - le statut doit être sélectionné
- Badges de couleur selon le statut :
  - `À faire`
  - `En cours`
  - `Terminé`
- Interface responsive pour mobile et ordinateur

## Remarque technique sur les routes API

Le cahier des charges mentionne parfois les endpoints au singulier, par exemple
`POST /task`, `PUT /task/:id` et `DELETE /task/:id`. Avec json-server, les routes
sont générées automatiquement à partir du nom de la collection dans `db.json`.
Comme la collection s'appelle `tasks`, les endpoints naturels sont donc :

- `GET /tasks`
- `POST /tasks`
- `PUT /tasks/:id`
- `DELETE /tasks/:id`

Le code utilise `/tasks` partout pour respecter le fonctionnement naturel de
json-server. Un fichier `routes.json` est aussi fourni pour supporter les routes
singulières `/task` et `/task/:id` si nécessaire.

## Structure du projet

```text
task-manager-react/
  db.json
  package.json
  README.md
  routes.json
  src/
    components/
      Navbar.jsx
      TaskCard.jsx
      TaskForm.jsx
    pages/
      Home.jsx
      AddTask.jsx
      EditTask.jsx
    services/
      taskService.js
    App.jsx
    main.jsx
    index.css
```

## Lien GitHub

```text
https://github.com/hala-tahajanan/task-manager-react.git
```
