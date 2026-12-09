# 🎉 Merci Lille - Backend API

![Node.js](https://img.shields.io/badge/Node.js-20+-green?logo=node.js)
![TypeScript](https://img.shields.io/badge/TypeScript-5.2-blue?logo=typescript)
![Express](https://img.shields.io/badge/Express-4.18-black?logo=express)
![MongoDB](https://img.shields.io/badge/MongoDB-8.0-green?logo=mongodb)
![Cloudinary](https://img.shields.io/badge/Cloudinary-1.41-blue)

API REST sécurisée pour la gestion d'événements musicaux avec authentification JWT, upload d'images vers Cloudinary, et synchronisation avec l'API Shotgun.

## 📋 Table des matières

- [Aperçu](#-aperçu)
- [Mises à Jour 2026](#-mises-à-jour-2026)
- [Technologies](#-technologies)
- [Installation](#-installation)
- [Configuration](#-configuration)
- [Scripts disponibles](#-scripts-disponibles)
- [Architecture](#-architecture)
- [API Endpoints](#-api-endpoints)
- [Sécurité](#-sécurité)
- [Intégration Shotgun](#-intégration-shotgun)
- [Déploiement](#-déploiement)

## 🎯 Aperçu

API Node.js/Express complète pour gérer :

- **Authentification administrateur** avec JWT et refresh tokens
- **Gestion d'événements** (CRUD complet)
- **Gestion de galerie photo** avec upload vers Cloudinary
- **Synchronisation Shotgun** pour import automatique des événements
- **Intégration serveur-à-serveur `shotnotif`** pour synchroniser automatiquement un événement détecté
- **Rate limiting** et protections contre les attaques
- **Validation des données** et sanitisation

## 🆕 Mises à Jour 2026

- Compatibilité Node récente renforcée : la chaîne JWT a été mise à jour pour éviter les crashs rencontrés avec des versions modernes de Node.
- La prévisualisation Shotgun retourne maintenant un vrai résumé métier : total analysé, événements à créer, événements à mettre à jour, `previewEvents`, titres créés et détails `avant / après`.
- L'import Shotgun prend désormais en compte les événements passés et futurs de l'organizer pour éviter les faux négatifs dans les previews et synchronisations.
- Une API machine-to-machine dédiée a été ajoutée pour `shotnotif` : `POST /api/integrations/shotnotif/events/detected`.
- Cette intégration est protégée par signature HMAC + timestamp, séparée des routes admin web, et exemptée de CSRF pour les appels serveur-à-serveur.
- Le backend gère l'idempotence côté synchronisation d'événement Shotgun avec des statuts internes `created`, `updated` et `unchanged`.

## 🚀 Technologies

### Core

- **Node.js 20+** - Environnement d'exécution
- **TypeScript 5.2** - Typage statique
- **Express 4.18** - Framework web
- **MongoDB 8.0** - Base de données NoSQL
- **Mongoose 8.0** - ODM pour MongoDB

### Authentification & Sécurité

- **jsonwebtoken 9.0** - Génération et validation JWT
- **bcryptjs 2.4** - Hashing des mots de passe
- **cookie-parser 1.4** - Parsing des cookies
- **helmet 7.1** - Headers de sécurité HTTP
- **express-mongo-sanitize 2.2** - Protection contre les injections NoSQL
- **express-rate-limit 7.1** - Rate limiting global
- **rate-limiter-flexible 8.1** - Rate limiting avancé avec MongoDB
- **express-validator 7.0** - Validation des requêtes

### Upload & Storage

- **cloudinary 1.41** - Stockage d'images cloud
- **multer 1.4** - Gestion des uploads multipart
- **multer-storage-cloudinary 4.0** - Intégration Multer-Cloudinary

### Intégrations

- **axios 1.6** - Client HTTP pour API Shotgun
- **cors 2.8** - Gestion CORS

### Logging

- **pino 9.4** - Logging structuré JSON
- **pino-pretty 11.2** - Pretty-printing en développement

### Développement

- **ts-node 10.9** - Exécution TypeScript direct
- **nodemon 3.0** - Hot reload en développement
- **dotenv 16.4** - Gestion des variables d'environnement
- **eslint 9.13** - Linting du code
- **prettier 3.3** - Formatage du code

## 📦 Installation

### Prérequis

- Node.js 18+ 
- npm ou yarn
- MongoDB (local ou Atlas)
- Compte Cloudinary
- Compte Shotgun (organisateur)

### Étapes d'installation

```bash
# Cloner le repository
git clone <votre-repo>

# Naviguer vers le dossier backend
cd backend-merci-lille

# Installer les dépendances
npm install

# Configurer les variables d'environnement
cp .env.example .env

# Compiler TypeScript
npm run build

# Lancer le serveur
npm start
```

Pour le développement avec hot reload :

```bash
npm run dev
```

Le serveur démarrera sur `http://localhost:3000`

## ⚙️ Configuration

### Variables d'environnement

Créez un fichier `.env` à la racine du projet backend :

```env
# ======================
# BASE DE DONNÉES
# ======================
MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/database?retryWrites=true&w=majority

# ======================
# SERVEUR
# ======================
PORT=3000
NODE_ENV=development

# ======================
# JWT - AUTHENTIFICATION
# ======================
# Secret pour les access tokens JWT (32+ caractères recommandés)
JWT_SECRET=votre_secret_jwt_tres_long_et_securise_minimum_32_caracteres

# Secret pour les refresh tokens JWT (différent du JWT_SECRET)
REFRESH_JWT_SECRET=votre_secret_refresh_token_different_et_securise

# ======================
# CLOUDINARY - STOCKAGE IMAGES
# ======================
CLOUDINARY_CLOUD_NAME=votre_cloud_name
CLOUDINARY_API_KEY=votre_api_key
CLOUDINARY_API_SECRET=votre_api_secret

# ======================
# SHOTGUN API - SYNCHRONISATION
# ======================
SHOTGUN_ORGANIZER_ID=183206
SHOTGUN_API_TOKEN=votre_token_shotgun_jwt

# ======================
# SHOTNOTIF - INTEGRATION SERVEUR A SERVEUR
# ======================
SHOTNOTIF_INTEGRATION_SECRET=change-me-shotnotif

# ======================
# CORS - ORIGINES AUTORISÉES
# ======================
# Liste des origines autorisées séparées par des virgules
CORS_ORIGINS=https://votre-frontend.com,http://localhost:5173

# ======================
# LOGGING
# ======================
# Niveau de log: trace, debug, info, warn, error, fatal
LOG_LEVEL=info
```

### Créer un administrateur

Après avoir configuré MongoDB, créez le premier compte administrateur :

```bash
npm run setup-admin
```

Le script vous demandera :
- Nom d'utilisateur
- Mot de passe

Le mot de passe sera automatiquement hashé avec bcrypt.

## 🛠 Scripts disponibles

```bash
# Développement - Lance avec hot reload
npm run dev

# Build - Compile TypeScript vers JavaScript
npm run build

# Production - Lance le serveur compilé
npm start

# Setup - Créer un compte administrateur
npm run setup-admin
```

## 🏗 Architecture

```
backend-merci-lille/
├── src/
│   ├── config/                 # Configuration
│   │   ├── auth.js            # Configuration JWT
│   │   ├── cloudinary.ts      # Configuration Cloudinary + Multer
│   │   └── database.ts        # Connexion MongoDB
│   │
│   ├── middleware/            # Middlewares Express
│   │   ├── auth.ts           # Authentification JWT
│   │   ├── csrf.ts           # Protection CSRF (double-submit)
│   │   ├── integrationAuth.ts # Auth machine-to-machine HMAC pour shotnotif
│   │   ├── rateLimiter.ts    # Rate limiting
│   │   └── validation.ts     # Validation des données
│   │
│   ├── models/               # Modèles Mongoose
│   │   ├── Admin.ts         # Administrateur
│   │   ├── Event.ts         # Événement
│   │   ├── Gallery.ts       # Image de galerie
│   │   └── RefreshToken.ts  # Token de rafraîchissement
│   │
│   ├── routes/              # Routes API
│   │   ├── auth.ts         # Authentification
│   │   ├── events.ts       # Événements (CRUD)
│   │   ├── gallery.ts      # Galerie (upload)
│   │   ├── integrations.ts # Intégrations serveur-à-serveur
│   │   └── shotgun-sync.ts # Synchronisation Shotgun
│   │
│   ├── services/           # Services métier
│   │   ├── shotgun.service.ts      # Client API Shotgun
│   │   └── shotgun-sync.service.ts # Logique de synchronisation
│   │
│   ├── utils/             # Utilitaires
│   │   └── logger.ts      # Configuration Pino logger
│   │
│   ├── env-loader.js       # Chargeur de variables d'environnement
│   └── index.ts           # Point d'entrée principal
│
├── dist/                  # Fichiers compilés (après build)
├── setup-admin.js        # Script de création d'admin
├── tsconfig.json         # Configuration TypeScript
└── package.json
```

## 🔌 API Endpoints

### Base URL

```
http://localhost:3000/api
```

En production : `https://votre-domaine.com/api`

---

### 🔐 Authentification (`/api/auth`)

#### `POST /api/auth/login`
Connexion administrateur

**Body:**
```json
{
  "username": "admin",
  "password": "motdepasse"
}
```

**Réponse:**
```json
{
  "message": "Login successful",
  "expiresIn": 900
}
```

**Cookies définis:**
- `accessToken` (HttpOnly, 15min)
- `refreshToken` (HttpOnly, 7 jours)

**Rate limit:** 5 tentatives / 15min par IP

---

#### `POST /api/auth/refresh`
Rafraîchir le token d'accès

**Headers:** Cookie avec `refreshToken`

**Réponse:**
```json
{
  "message": "Token refreshed successfully",
  "expiresIn": 900
}
```

**Cookie mis à jour:**
- `accessToken` (nouveau token)

---

#### `POST /api/auth/logout`
Déconnexion

**Headers:** Cookie avec `accessToken`

**Réponse:**
```json
{
  "message": "Logged out successfully"
}
```

**Cookies supprimés:** `accessToken`, `refreshToken`

---

#### `GET /api/auth/csrf`
Obtenir un token CSRF pour les requêtes

**Réponse:**
```json
{
  "message": "CSRF token generated"
}
```

**Cookie défini:**
- `csrf-token` (non-HttpOnly, 12 heures, readable par le client)

**Note:** Le client doit inclure ce token dans le header `X-CSRF-Token` pour toutes les requêtes non-GET.

---

#### `GET /api/auth/verify`
Vérifier la validité du token

**Headers:**
- Cookie avec `accessToken`
- `X-Requested-With: XMLHttpRequest`

**Réponse:**
```json
{
  "valid": true,
  "admin": {
    "id": "admin_id"
  }
}
```

---

### 📅 Événements (`/api/events`)

#### `GET /api/events`
Récupérer tous les événements (publics uniquement)

**Query params:**
- `includeHidden=true` (admin uniquement) - Inclure les événements masqués

**Réponse:**
```json
[
  {
    "_id": "event_id",
    "title": "Soirée Électro #001",
    "eventNumber": "001",
    "city": "Lille",
    "country": "France",
    "date": "2024-12-31T20:00:00.000Z",
    "time": "20h00",
    "genres": ["Techno", "House"],
    "ticketLink": "https://shotgun.live/...",
    "isPast": false,
    "isHidden": false,
    "isFeatured": true,
    "imageSrc": "https://res.cloudinary.com/...",
    "imagePublicId": "mercilille-events/event_...",
    "shotgunId": 123456,
    "order": 0,
    "createdAt": "2024-01-01T00:00:00.000Z",
    "updatedAt": "2024-01-01T00:00:00.000Z"
  }
]
```

---

#### `GET /api/events/:id`
Récupérer un événement spécifique

**Réponse:** Objet événement (voir ci-dessus)

---

#### `POST /api/events` 🔒
Créer un nouvel événement

**Headers:** 
- Cookie avec `accessToken`
- `Content-Type: multipart/form-data`
- `X-Requested-With: XMLHttpRequest`

**Body (FormData):**
```
title: "Soirée Électro #001"
city: "Lille"
country: "France"
date: "2024-12-31"
time: "20h00"
genres: ["Techno", "House"]  // JSON string
ticketLink: "https://shotgun.live/..."
image: [File]  // Image (max 3MB)
```

**Validations:**
- `title`: requis, 3-200 caractères
- `city`: requis, 2-100 caractères
- `date`: requis, format date valide
- `time`: requis
- `ticketLink`: requis, URL valide
- `image`: requis, types autorisés: jpg, jpeg, png, gif, webp

**Réponse:** Objet événement créé

**Rate limit:** 10 uploads / minute

---

#### `PUT /api/events/:id` 🔒
Mettre à jour un événement

**Headers:** Identiques à POST
**Body:** Identique à POST (tous les champs sont optionnels sauf si logique métier)

---

#### `DELETE /api/events/:id` 🔒
Supprimer un événement

**Headers:** 
- Cookie avec `accessToken`
- `X-Requested-With: XMLHttpRequest`

**Réponse:**
```json
{
  "message": "Event deleted successfully"
}
```

**Note:** Supprime également l'image de Cloudinary et renuméroте les événements visibles.

---

#### `PUT /api/events/update-order` 🔒
Réorganiser l'ordre des événements

**Body:**
```json
{
  "orderedIds": ["id1", "id2", "id3"]
}
```

---

#### `PATCH /api/events/:id/hide` 🔒
Masquer un événement

#### `PATCH /api/events/:id/unhide` 🔒
Afficher un événement masqué

#### `POST /api/events/hide-multiple` 🔒
Masquer plusieurs événements

**Body:**
```json
{
  "eventIds": ["id1", "id2"]
}
```

#### `POST /api/events/unhide-multiple` 🔒
Afficher plusieurs événements

#### `PATCH /api/events/:id/feature` 🔒
Marquer comme événement phare

#### `PATCH /api/events/:id/unfeature` 🔒
Retirer le statut phare

#### `POST /api/events/feature-multiple` 🔒
Marquer plusieurs comme phares

#### `POST /api/events/unfeature-multiple` 🔒
Retirer le statut phare de plusieurs

#### `POST /api/events/renumber-all` 🔒
Forcer la renumérotation de tous les événements visibles

---

### 🖼️ Galerie (`/api/gallery`)

#### `GET /api/gallery`
Récupérer toutes les images

**Réponse:**
```json
[
  {
    "_id": "image_id",
    "imageSrc": "https://res.cloudinary.com/...",
    "imagePublicId": "mercilille-gallery/gallery_...",
    "order": 0,
    "createdAt": "2024-01-01T00:00:00.000Z"
  }
]
```

---

#### `POST /api/gallery` 🔒
Upload d'images dans la galerie

**Headers:**
- Cookie avec `accessToken`
- `Content-Type: multipart/form-data`
- `X-Requested-With: XMLHttpRequest`

**Body (FormData):**
```
images: [File, File, ...]  // Max 10 images, 5MB chacune
```

**Réponse:** Array des images créées

**Rate limit:** 10 uploads / minute

---

#### `DELETE /api/gallery/:id` 🔒
Supprimer une image

#### `POST /api/gallery/delete-multiple` 🔒
Supprimer plusieurs images

**Body:**
```json
{
  "imageIds": ["id1", "id2"]
}
```

#### `PUT /api/gallery/update-order` 🔒
Réorganiser l'ordre des images

**Body:**
```json
{
  "orderedIds": ["id1", "id2", "id3"]
}
```

---

### 🎫 Synchronisation Shotgun (`/api/shotgun-sync`) 🔒

Toutes les routes nécessitent une authentification.

#### `GET /api/shotgun-sync/test`
Tester la connexion à l'API Shotgun

**Réponse:**
```json
{
  "success": true,
  "message": "✅ Connection to Shotgun API successful"
}
```

---

#### `GET /api/shotgun-sync/preview`
Prévisualiser les événements Shotgun sans les importer

**Réponse:**
```json
{
  "success": true,
  "message": "Preview ready: 4 to create, 2 to update",
  "data": {
    "total": 32,
    "created": 4,
    "updated": 2,
    "previewEvents": [/* grille finale preview */],
    "createdEvents": [
      {
        "shotgunId": 123456,
        "title": "Soirée Électro",
        "startTime": "2026-12-31T20:00:00Z",
        "isPast": false
      }
    ],
    "updatedEvents": [
      {
        "shotgunId": 987654,
        "title": "Event existant",
        "changes": [
          {
            "field": "Titre",
            "before": "Ancien titre",
            "after": "Nouveau titre"
          }
        ]
      }
    ],
    "errors": []
  }
}
```

---

#### `POST /api/shotgun-sync/sync-all`
Synchroniser tous les événements Shotgun

**Réponse:**
```json
{
  "success": true,
  "message": "Synchronization completed: 5 created, 2 updated",
  "data": {
    "created": 5,
    "updated": 2,
    "errors": [],
    "events": [/* ... */]
  }
}
```

**Traitement:**
1. Récupère tous les événements depuis Shotgun API
2. Pour chaque événement :
   - Vérifie s'il existe déjà (via `shotgunId`)
   - Télécharge l'image de couverture
   - Upload vers Cloudinary
   - Crée ou met à jour l'événement en base
3. Retourne le résumé

---

#### `POST /api/shotgun-sync/sync-event/:shotgunId`
Synchroniser un événement spécifique

**Params:** `shotgunId` - ID de l'événement sur Shotgun

**Réponse:**
```json
{
  "success": true,
  "message": "Event synchronized successfully",
  "data": {/* événement créé/mis à jour */}
}
```

---

### 🤖 Intégrations Serveur-à-Serveur (`/api/integrations`)

Ces routes sont destinées aux appels machine-to-machine. Elles n'utilisent ni cookie admin, ni JWT d'interface web, ni CSRF. Elles sont protégées par signature HMAC + timestamp.

#### `POST /api/integrations/shotnotif/events/detected`
Endpoint appelé par `shotnotif` lorsqu'un nouvel événement doit être importé dans Merci Lille.

**Headers requis :**
```text
Content-Type: application/json
X-Integration-Timestamp: <unix timestamp en secondes>
X-Integration-Signature: sha256=<digest_hex>
```

**Body :**
```json
{
  "organizerId": "183206",
  "shotgunEventId": 410006,
  "requestId": "shotnotif-410006-2026-04-07T12:00:00.000Z",
  "detectedAt": "2026-04-07T12:00:00.000Z",
  "trigger": "new_event_detected",
  "source": "shotnotif",
  "eventName": "Nom optionnel"
}
```

**Contrat de signature HMAC :**
```text
<timestamp>
<HTTP_METHOD>
<PATH>
<organizerId>
<shotgunEventId>
<requestId>
<detectedAt>
<trigger>
```

**Réponse :**
```json
{
  "success": true,
  "message": "Event synchronized successfully",
  "data": {
    "requestId": "shotnotif-410006-2026-04-07T12:00:00.000Z",
    "organizerId": "183206",
    "shotgunEventId": 410006,
    "status": "created",
    "event": {/* événement Mongo */}
  }
}
```

**Notes :**
- Le `GET` sur cette URL retourne normalement `404`.
- Un `POST` sans headers HMAC retourne `401`.
- L'intégration est aujourd'hui scoped à l'organizer `183206`.

---

### 🏥 Health Check

#### `GET /health`
Vérifier l'état du serveur

**Réponse:**
```json
{
  "status": "OK",
  "timestamp": "2024-11-01T12:00:00.000Z",
  "uptime": 3600
}
```

**Note:** Pas de rate limiting sur cette route (utilisée pour monitoring)

---

## 🔒 Sécurité

### Authentification

- ✅ **JWT avec Access + Refresh Tokens**
  - Access Token : 15 minutes (cookie HttpOnly)
  - Refresh Token : 7 jours (cookie HttpOnly)
- ✅ **Bcrypt** pour hasher les mots de passe (10 rounds)
- ✅ **Cookie-based** avec flags sécurisés :
  - `httpOnly: true` - Inaccessible depuis JavaScript
  - `secure: true` (en HTTPS) - Transmission uniquement en HTTPS
  - `sameSite: 'strict'` - Protection CSRF

### Protection contre les attaques

#### Rate Limiting

**Global** (toutes les routes):
- 100 requêtes / 15 minutes par IP

**Login** (`/api/auth/login`):
- 5 tentatives / 15 minutes par IP
- Utilise MongoDB pour persistance (rate-limiter-flexible)

**Upload** (`/api/gallery`, `/api/events`):
- 10 uploads / minute

#### Headers de sécurité (Helmet)

```javascript
- Content-Security-Policy
- X-DNS-Prefetch-Control
- X-Frame-Options
- X-Content-Type-Options
- X-XSS-Protection
```

#### Sanitisation des données

- ✅ **express-mongo-sanitize** - Protection contre les injections NoSQL
- ✅ **express-validator** - Validation stricte des entrées
- ✅ **Multer file filter** - Vérification du type MIME des uploads

#### Protection CSRF (Double-Submit Pattern)

- ✅ **Token CSRF** généré côté serveur (32 bytes aléatoires)
- ✅ **Cookie non-HttpOnly** - Le client peut lire le token
- ✅ **Header X-CSRF-Token** - Le client doit envoyer le token dans ce header
- ✅ **Validation** - Le serveur vérifie que cookie === header
- ✅ **Expiration** - 12 heures, rechargé à chaque login/refresh
- ✅ **Protection** - Appliquée sur toutes les routes POST, PUT, PATCH, DELETE
- Header `X-Requested-With: XMLHttpRequest` obligatoire pour toutes les requêtes protégées

#### Autres protections

- ✅ **Trust proxy** configuré pour le reverse proxy (Nginx Proxy Manager)
- ✅ **Limite de taille des requêtes** : 5MB
- ✅ **CORS** strictement configuré
- ✅ **Logs sécurisés** sans données sensibles
- ✅ **Validation d'URL** pour prévenir les injections

### Révocation des tokens

- ✅ Les refresh tokens sont stockés en base MongoDB
- ✅ Révocation automatique au logout
- ✅ Limitation à 5 tokens actifs par admin (multi-device)
- ✅ Expiration automatique avec TTL MongoDB

### Rapport de sécurité complet

Consultez `/SECURITY_AUDIT_REPORT.md` et `/SECURITY_IMPLEMENTATION_PLAN.md` à la racine du projet.

## 🔢 Système de numérotation des événements

L'API implémente un système de numérotation automatique sophistiqué pour les événements.

### Logique de numérotation

- **Événements visibles** : Numérotés séquentiellement `001`, `002`, `003`, etc.
- **Événements masqués** : Préfixés avec `HIDDEN_{mongoId}`
- **Numéros temporaires** : `TEMP_{index}_{timestamp}` pendant les mises à jour

### Algorithme à 3 étapes (renumbering)

Pour éviter les conflits de contraintes uniques lors de la renumérotation :

1. **Étape 1** : Marquer tous les événements masqués avec le préfixe `HIDDEN_`
2. **Étape 2** : Appliquer des numéros temporaires à tous les événements visibles
3. **Étape 3** : Appliquer les numéros définitifs séquentiels

**Avantages :**
- ✅ Évite les duplications de numéros
- ✅ Supporte le masquage/affichage sans casser la séquence
- ✅ Thread-safe grâce au verrouillage Promise
- ✅ Maintient la cohérence de l'ordre

### Déclencheurs de renumérotation

- Création d'un nouvel événement visible
- Suppression d'un événement visible
- Masquage/affichage d'un événement
- Réorganisation manuelle via `/api/events/update-order`
- Commande manuelle via `/api/events/renumber-all`

## 🎫 Intégration Shotgun

L'API permet la synchronisation automatique avec Shotgun, une plateforme de billetterie événementielle.

### Configuration

```env
SHOTGUN_ORGANIZER_ID=183206
SHOTGUN_API_TOKEN=votre_token_jwt_shotgun
SHOTNOTIF_INTEGRATION_SECRET=change-me-shotnotif
```

### Obtenir un token Shotgun

1. Connectez-vous à votre compte organisateur Shotgun
2. Accédez à votre profil / API
3. Générez un token JWT
4. Copiez-le dans `.env`

### Fonctionnement

Le service `shotgun.service.ts` :
- Se connecte à l'API Smartboard Shotgun
- Récupère les événements de votre compte organisateur
- Gère la pagination (100 événements par page)
- Filtre les événements passés

Le service `shotgun-sync.service.ts` :
- Mappe les données Shotgun vers le modèle Event
- Télécharge les images de couverture
- Upload vers Cloudinary
- Crée ou met à jour les événements
- Gère les doublons via `shotgunId`

L'intégration `shotnotif` :
- utilise `POST /api/integrations/shotnotif/events/detected`
- vérifie une signature HMAC avec `SHOTNOTIF_INTEGRATION_SECRET`
- délègue ensuite la création / mise à jour au service Shotgun existant
- est pensée pour une communication serveur-à-serveur indépendante de l'auth admin web

### Guide complet

Consultez `/SHOTGUN_INTEGRATION_GUIDE.md` pour plus de détails.

## 📊 Base de données MongoDB

### Collections

#### `admins`
Administrateurs du système

```javascript
{
  username: String (unique),
  password: String (bcrypt hash),
  createdAt: Date
}
```

#### `events`
Événements

```javascript
{
  title: String (required),
  eventNumber: String (unique, sparse),
  order: Number,
  city: String (required),
  country: String,
  date: Date (required),
  time: String (required),
  genres: [String],
  ticketLink: String (required),
  isPast: Boolean,
  imageSrc: String (required),
  imagePublicId: String (required),
  shotgunId: Number (unique, sparse),
  isHidden: Boolean,
  isFeatured: Boolean,
  createdAt: Date,
  updatedAt: Date
}
```

#### `galleries`
Images de galerie

```javascript
{
  imageSrc: String (required),
  imagePublicId: String (required),
  order: Number,
  createdAt: Date
}
```

#### `refreshtokens`
Tokens de rafraîchissement

```javascript
{
  token: String (unique),
  adminId: ObjectId (ref: Admin),
  expiresAt: Date,
  ipAddress: String,
  userAgent: String,
  isRevoked: Boolean,
  lastUsedAt: Date,
  createdAt: Date
}
```

**Index TTL:** Suppression automatique après expiration

### Connexion

La connexion MongoDB est gérée dans `src/config/database.ts` avec retry automatique.

## 🚀 Déploiement

### Production (serveur auto-hébergé)

L'API tourne sur le NAS dans un conteneur Docker construit avec le `Dockerfile`
du repo (build TypeScript puis `node dist/index.js`), derrière Nginx Proxy Manager
(HTTPS Let's Encrypt) sur `https://api.mercilille.com`. Le serveur redéploie
automatiquement après chaque push sur `main`. Les variables d'environnement sont
celles de `.env.example`, posées dans la config du conteneur.

```bash
docker build -t merci-lille-api .
docker run -p 3000:3000 --env-file .env merci-lille-api
```

### Render / Heroku

1. **Créer le service web**
   - Connecter votre repo GitHub
   - Sélectionner `backend-merci-lille` comme root directory

2. **Variables d'environnement**
   - Configurer toutes les variables listées dans `.env`
   - `NODE_ENV=production`

3. **Build Command**
   ```bash
   npm install && npm run build
   ```

4. **Start Command**
   ```bash
   npm start
   ```

### Configuration pour production

#### Trust Proxy

Déjà configuré dans `src/index.ts` :

```typescript
app.set('trust proxy', 1);
```

#### CORS

Mettre à jour les origines autorisées :

```typescript
cors({
  origin: [
    'https://votre-frontend.com',
    'http://localhost:5173' // Retirer en production
  ],
  credentials: true
})
```

#### Base de données

Utilisez MongoDB Atlas pour la production :
- Créer un cluster
- Configurer les IP whitelist
- Copier la connection string dans `MONGODB_URI`

### Monitoring

#### Logs

Les logs sont écrits dans la console. Utilisez un service comme :
- **Docker** : `docker logs <conteneur>` sur le serveur
- **Render** : Logs intégrés
- **Loggly**
- **Papertrail**
- **Datadog**

#### Health Check

Configurez le monitoring avec l'endpoint `/health`

### Performance

#### Optimisations activées

- ✅ Index MongoDB sur les champs fréquemment requêtés
- ✅ Compression des images via Cloudinary
- ✅ Rate limiting pour éviter l'abus
- ✅ TTL sur les refresh tokens pour nettoyer la base

## 📊 Logging (Pino)

Le backend utilise **Pino**, un logger JSON ultra-rapide pour Node.js.

### Configuration

Le logger est configuré dans `src/utils/logger.ts` avec :

- **En développement** :
  - Pretty-printing avec couleurs (pino-pretty)
  - Format lisible pour les humains
  - Timestamp formaté

- **En production** :
  - Logs structurés en JSON
  - Optimisés pour les outils de monitoring (Datadog, Loggly, etc.)
  - Haute performance

### Niveaux de log

Configurés via la variable `LOG_LEVEL` :

- `trace` - Détails très verbeux
- `debug` - Informations de débogage
- `info` - Informations générales (défaut)
- `warn` - Avertissements
- `error` - Erreurs
- `fatal` - Erreurs fatales

### Exemples de logs

```bash
# Connexion MongoDB
📱 Connecté à MongoDB

# Shotgun sync
🔍 Fetching events for organizer ID: 183206
✅ Successfully fetched 10 total events from Shotgun

# Authentification
🔐 Login attempt from IP: 192.168.1.1
✅ Login successful for user: admin

# Erreurs
❌ Authentication failed: Invalid credentials
```

### Sécurité des logs

- ✅ Pas de mots de passe loggés
- ✅ Pas de tokens JWT complets
- ✅ Pas de données sensibles (emails complets, etc.)
- ✅ IP anonymisées en production (optionnel)

## 🐛 Debugging

### Problèmes courants

**Erreur de connexion MongoDB**
- Vérifiez `MONGODB_URI`
- Vérifiez que l'IP du serveur est whitelistée sur MongoDB Atlas

**Images ne s'uploadent pas**
- Vérifiez les credentials Cloudinary
- Vérifiez les limites de taille (3MB événements, 5MB galerie)
- Vérifiez le format (jpg, jpeg, png, gif, webp uniquement)

**Shotgun sync échoue**
- Vérifiez `SHOTGUN_API_TOKEN` et `SHOTGUN_ORGANIZER_ID`
- Testez avec `/api/shotgun-sync/test`
- Vérifiez les logs du serveur

**Rate limiting trop strict**
- Ajustez les valeurs dans `src/index.ts`
- Pour le dev, vous pouvez temporairement les désactiver

## 🧪 Tests

### Test manuel avec cURL

**Test de connexion:**
```bash
curl http://localhost:3000/health
```

**Test login:**
```bash
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -H "X-Requested-With: XMLHttpRequest" \
  -d '{"username":"admin","password":"motdepasse"}' \
  -c cookies.txt
```

**Test route protégée:**
```bash
curl http://localhost:3000/api/events?includeHidden=true \
  -b cookies.txt
```

### Test avec Postman

Collection disponible sur demande.

## 📄 License

Ce projet est la propriété de **Merci Lille**.

## 👨‍💻 Développement

Développé par [fouzi-dev.fr](https://fouzi-dev.fr)

## 📞 Support

Pour toute question ou problème :
- Consultez la documentation frontend : `/frontend-merci-lille/README.md`
- Consultez le guide Shotgun : `/SHOTGUN_INTEGRATION_GUIDE.md`
- Consultez le rapport de sécurité : `/SECURITY_AUDIT_REPORT.md`

## 🤝 Contribution

Pour contribuer au projet :

1. Fork le projet
2. Créer une branche feature (`git checkout -b feature/AmazingFeature`)
3. Commit les changements (`git commit -m 'Add AmazingFeature'`)
4. Push vers la branche (`git push origin feature/AmazingFeature`)
5. Ouvrir une Pull Request

---

**© 2024-présent Merci Lille. Tous droits réservés.**

