# TP26 - Microservices avec MySQL Persistant

```
╔═══════════════════════════════════════════════════════════════════╗
║                                                                   ║
║    █▀▄▀█ █ █▀▀ █▀█ █▀█ █▀ █▀▀ █▀█ █░█ █ █▀▀ █▀▀ █▀              ║
║    █░▀░█ █ █▄▄ █▀▄ █▄█ ▄█ ██▄ █▀▄ ▀▄▀ █ █▄▄ ██▄ ▄█              ║
║                                                                   ║
║    ┌─────────┐    ┌─────────┐    ┌─────────┐                     ║
║    │ Gateway │ ── │ Services│ ── │  MySQL  │                     ║
║    └─────────┘    └─────────┘    └─────────┘                     ║
║                                                                   ║
╚═══════════════════════════════════════════════════════════════════╝
```

## 🎯 Évolution depuis TP25

| Aspect | TP25 | TP26 |
|--------|------|------|
| Base de données | H2 (mémoire) | MySQL (persistant) |
| Données | Perdues au redémarrage | Conservées |
| Volumes | Non | Docker Volumes |
| Production | Dev only | Production-ready |

## 🐳 Configuration MySQL

```yaml
services:
  mysql:
    image: mysql:8
    environment:
      MYSQL_ROOT_PASSWORD: root
      MYSQL_DATABASE: microservices
    volumes:
      - mysql_data:/var/lib/mysql   # Persistance!
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
```

## 📁 Structure

```
TP26/
├── eureka-server/
├── gateway/
├── service-client/
│   └── application.yml    # spring.datasource.url: jdbc:mysql://...
├── service-voiture/
├── docker-compose.yml
└── init.sql               # Script d'initialisation
```

## ⚙️ Configuration Service

```yaml
spring:
  datasource:
    url: jdbc:mysql://mysql:3306/microservices
    username: root
    password: root
  jpa:
    hibernate:
      ddl-auto: update
    properties:
      hibernate:
        dialect: org.hibernate.dialect.MySQL8Dialect
```

## 🚀 Démarrage

```bash
# Lancer tout
docker-compose up -d

# Vérifier MySQL est prêt
docker-compose logs mysql | grep "ready for connections"

# Puis lancer les services
docker-compose up -d --no-deps service-client service-voiture
```

## 💾 Volumes Docker

```bash
# Lister les volumes
docker volume ls

# Inspecter
docker volume inspect tp26_mysql_data

# Backup
docker run --rm -v tp26_mysql_data:/data -v $(pwd):/backup \
  alpine tar cvf /backup/mysql_backup.tar /data
```

## 📸 Captures

![Architecture](img.png)
![MySQL Status](img_1.png)
![Data Persistence](img_2.png)

---
*TP26 - Données persistantes en production*
