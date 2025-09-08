# AlertOMatic

Micro-service Symfony de traitement d'erreurs de monitoring web en temps réel pour générer des alertes intelligentes.

## 🏗️ Architecture

**Stack technique :**
- Symfony 7.3
- PostgreSQL 15
- RabbitMQ 3
- FrankenPHP (serveur web)
- Docker & Docker Compose

**Flux de données :**
```
RabbitMQ → Consumer → PostgreSQL → API REST
```

## 🚀 Installation et démarrage

### Prérequis
- Docker
- Docker Compose

### Lancement du projet

1. **Cloner le projet**
```bash
git clone <url-du-repo>
cd AlertOMatic
```

2. **Démarrer les containers**
```bash
docker-compose up -d
```

3. **Vérifier les services**
```bash
docker-compose ps
```

4. **Rentrer dans le container**
```bash
docker compose exec app sh
```

### Services disponibles

| Service | URL | Identifiants |
|---------|-----|--------------|
| **Application Symfony** | http://localhost:8000 | - |
| **RabbitMQ Management** | http://localhost:15672 | admin / password |
| **PostgreSQL** | localhost:5432 | alertomatic / password |

## 🔧 Configuration

Les variables d'environnement sont définies dans `docker-compose.yml` :

- `DATABASE_URL` : Connexion PostgreSQL
- `MESSENGER_TRANSPORT_DSN` : Connexion RabbitMQ
