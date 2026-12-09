# WelcomeSite

Mini site vitrine Spring Boot + Thymeleaf, sans base de données.

## Prérequis pour lancer en local
- Java 21
- Maven 3.9+ (la commande `mvn` doit être disponible)

## Lancement
- Linux/macOS : `./run.sh` (au besoin : `chmod +x run.sh`)
- Windows : double-cliquer sur `run.bat`, ou lancer `mvn spring-boot:run`

Puis ouvrir http://localhost:8080

## Docker
Construire l'image :
```bash
docker build -t welcome-site .
```

Lancer le conteneur :
```bash
docker run --rm -p 8080:8080 welcome-site
```

## Déploiement Render
1. Pousser le contenu du projet sur GitHub.
2. Dans Render, créer un **New Web Service** et connecter le dépôt.
3. Choisir **Docker** comme environnement.
4. Laisser Render utiliser le `Dockerfile` à la racine.
5. Déployer.

Le port est configuré avec `server.port=${PORT:8080}` pour accepter le port fourni par Render.
