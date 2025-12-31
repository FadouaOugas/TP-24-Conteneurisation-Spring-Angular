# Smart Home Application

Application de gestion domotique avec backend Spring Boot et frontend Angular.

## Description

Projet refactorisé et personnalisé pour la gestion d'appareils domotiques. Cette application permet de gérer des appareils électroniques et leurs catégories via une interface web moderne.

## Structure du projet

- `Smart_Home_back/` - Backend Spring Boot
- `smartHome-front/` - Frontend Angular

## Stack technique

- **Backend** : Spring Boot 3.1.5, Java 17, Spring Data JPA, MySQL
- **Frontend** : Angular 14, TypeScript, PrimeNG, Tailwind CSS
- **Infrastructure** : Docker, Docker Compose
- **Base de données** : MySQL

## Installation

### Prérequis

- Docker et Docker Compose
- Java 17+ (pour développement local)
- Node.js 18+ (pour développement local)

### Démarrage avec Docker

```bash
docker-compose up -d
```

### Démarrage en développement

#### Backend

```bash
cd Smart_Home_back
./mvnw spring-boot:run
```

#### Frontend

```bash
cd smartHome-front
npm install
npm start
```

## Utilisation

Une fois les services démarrés, accédez à :

- **Frontend** : http://localhost:4200 (développement) ou http://localhost (production)
- **Backend API** : http://localhost:8085
- **phpMyAdmin** : http://localhost:8081

## Ports

| Service | Port |
|---------|------|
| Backend | 8085 |
| Frontend | 4200 (dev) / 80 (prod) |
| MySQL | 3306 |
| phpMyAdmin | 8081 |

## Auteur

**Fadoua Ougas**
