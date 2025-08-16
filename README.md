# Application Web de Gestion de Boulangerie

Ce projet vise à fournir une solution complète pour la gestion d'une boulangerie artisanale :
- Gestion des utilisateurs (gérant, employé, client)
- Gestion des produits, commandes, livraisons, promotions
- Support client via chat
- Facturation PDF

## Structure du projet
- `backend/` : API Node.js/Express
- `frontend/` : Application React (PWA)
- `docs/` : Documentation technique et utilisateur

## Installation rapide

### Backend
```
cd backend
npm install
```

### Frontend
```
cd frontend
npm install --legacy-peer-deps
```

## Lancement

### Backend
```
cd backend
node index.js
```

### Frontend
```
cd frontend
npm start
```

## Fonctionnalités principales
- Authentification sécurisée (JWT)
- Gestion des rôles et droits d'accès
- CRUD produits, commandes, clients
- Suivi des livraisons en temps réel
- Génération et envoi de factures PDF
- Promotions et packs
- Chat support client

## À venir
- Modèles de données
- Endpoints API
- UI/UX responsive

---

> Projet réalisé par [Votre Nom] dans le cadre d'un projet étudiant.
