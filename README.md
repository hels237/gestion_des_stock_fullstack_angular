# 📦 Application de Gestion de Stock

Une application complète de gestion de stock développée avec **Spring Boot** (Backend) et **Angular 17** (Frontend).

## 🏗️ Architecture

### Backend (API REST)
- **Framework**: Spring Boot 3.4.5
- **Base de données**: PostgreSQL
- **Sécurité**: Spring Security + JWT
- **Documentation API**: OpenAPI/Swagger
- **Stockage photos**: Flickr4Java

### Frontend
- **Framework**: Angular 17
- **Styling**: TailwindCSS
- **Génération API**: OpenAPI Generator
- **Rendu**: Server-Side Rendering (SSR)

## 🚀 Fonctionnalités

### 📋 Gestion des Articles
- CRUD complet des articles
- Gestion des catégories
- Historique des mouvements
- Upload et gestion des photos
- Recherche par catégorie

### 👥 Gestion des Clients & Fournisseurs
- Gestion complète des clients
- Gestion des fournisseurs
- Historique des transactions

### 📦 Gestion des Commandes
- **Commandes clients** avec états :
  - En cours de préparation
  - Commande validée
  - Commande livrée
- **Commandes fournisseurs** avec suivi complet
- Modification des quantités et articles
- Gestion des lignes de commande

### 💰 Gestion des Ventes
- Enregistrement des ventes
- Suivi des performances
- Historique détaillé

### 📊 Mouvements de Stock
- **Entrées de stock** (commandes fournisseurs)
- **Sorties de stock** (ventes, commandes clients)
- **Corrections de stock** (+ et -)
- Calcul du stock réel en temps réel
- Consultation de l'historique

### 🔐 Authentification & Autorisation
- Système d'authentification JWT
- Gestion des rôles utilisateurs
- Réinitialisation de mot de passe
- Gestion des entreprises

### 📸 Gestion des Photos
- Upload d'images via Flickr
- Association photos-articles
- Gestion des médias

## 🛠️ Installation et Configuration

### Prérequis
- Java 17+
- Node.js 18+
- PostgreSQL
- Maven

### Backend (API)

1. **Configuration de la base de données**
   ```yaml
   # src/main/resources/application.yml
   spring:
     datasource:
       url: jdbc:postgresql://localhost:5432/gestion_des_stock_angular
       username: votre_username
       password: votre_password
   ```

2. **Configuration JWT**
   ```yaml
   jwt:
     secret: votre_secret_key_32_caracteres_minimum
   ```

3. **Configuration Flickr** (optionnel)
   ```yaml
   flickr:
     apiKey: votre_api_key
     apiSecret: votre_api_secret
   ```

4. **Démarrage**
   ```bash
   mvn spring-boot:run
   ```

L'API sera accessible sur `http://localhost:8080`

### Frontend (Angular)

1. **Installation des dépendances**
   ```bash
   cd Frontend-gs
   npm install
   ```

2. **Génération du client API**
   ```bash
   npm run openapi:gen
   ```

3. **Démarrage en développement**
   ```bash
   npm start
   ```

4. **Build de production**
   ```bash
   npm run build
   ```

L'application sera accessible sur `http://localhost:4200`

## 📡 API Endpoints

### Authentification
- `POST /api/auth/authenticate` - Connexion
- `POST /api/auth/register` - Inscription

### Articles
- `GET /api/articles` - Liste des articles
- `POST /api/articles` - Créer un article
- `PUT /api/articles/{id}` - Modifier un article
- `DELETE /api/articles/{id}` - Supprimer un article
- `GET /api/articles/category/{categoryId}` - Articles par catégorie
- `GET /api/articles/{id}/historique` - Historique d'un article

### Commandes
- `GET /api/commandesclients` - Commandes clients
- `POST /api/commandesclients` - Créer une commande client
- `PUT /api/commandesclients/{id}/etat` - Modifier l'état
- `GET /api/commandesfournisseurs` - Commandes fournisseurs

### Stock
- `GET /api/mvtstk/stockreel/{idArticle}` - Stock réel d'un article
- `POST /api/mvtstk/entree` - Entrée de stock
- `POST /api/mvtstk/sortie` - Sortie de stock
- `POST /api/mvtstk/correction` - Correction de stock

### Documentation complète
Accédez à la documentation Swagger : `http://localhost:8080/swagger-ui.html`

## 🗂️ Structure du Projet

```
gestion-de-stock/
├── src/main/java/com/bouali/gestiondestock/
│   ├── config/          # Configuration Spring
│   ├── controller/      # Contrôleurs REST
│   ├── dto/            # Data Transfer Objects
│   ├── model/          # Entités JPA
│   ├── repository/     # Repositories JPA
│   ├── services/       # Services métier
│   ├── validator/      # Validateurs
│   └── exception/      # Gestion des exceptions
├── Frontend-gs/
│   ├── src/app/
│   │   ├── core/       # Services, guards, interceptors
│   │   ├── features/   # Composants fonctionnels
│   │   ├── models/     # Modèles TypeScript
│   │   └── shared/     # Composants partagés
│   └── ...
└── README.md
```

## 🔄 Workflow de Développement

### États des Commandes
1. **En cours de préparation** - Commande créée
2. **Commande validée** - Commande confirmée
3. **Commande livrée** - Commande finalisée

### Mouvements de Stock
- **Entrée** : Réception de marchandises (commandes fournisseurs)
- **Sortie** : Expédition (ventes, commandes clients)
- **Correction** : Ajustements d'inventaire

## 🧪 Tests

### Backend
```bash
mvn test
```

### Frontend
```bash
cd Frontend-gs
npm test
```

## 🚀 Déploiement

### Backend
```bash
mvn clean package
java -jar target/gestiondestock-0.0.1-SNAPSHOT.jar
```

### Frontend
```bash
npm run build
# Déployer le contenu du dossier dist/
```

## 🐳 Déploiement avec Docker

### Démarrage rapide
```bash
docker-compose up -d
```

### Services disponibles
- **Frontend**: http://localhost
- **Backend API**: http://localhost:8080
- **Swagger UI**: http://localhost:8080/swagger-ui.html
- **Base de données**: PostgreSQL sur le port 5432

### Commandes utiles
```bash
# Construire et démarrer
docker-compose up --build

# Arrêter les services
docker-compose down

# Voir les logs
docker-compose logs -f

# Nettoyer les volumes
docker-compose down -v
```

## 📈 Fonctionnalités à Venir

- [ ] Statistiques avancées (articles les plus vendus)
- [ ] Clients les plus fidèles
- [ ] Rapports par période
- [ ] Module de mailing automatique
- [ ] Vérifications de suppression renforcées

