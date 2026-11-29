# Image de base légère avec Java 17 (version du projet)
FROM eclipse-temurin:17-jre-alpine

# Dossier de travail dans le conteneur
WORKDIR /app

# Copier le livrable créé par Maven
COPY target/backend-1.0.0.jar app.jar

# Port de l'application Spring Boot
EXPOSE 8080

# Commande lancée au démarrage du conteneur
ENTRYPOINT ["java", "-jar", "app.jar"]
