
FROM eclipse-temurin:22-jre

WORKDIR /app

COPY target/Deployment_Demo-0.0.1-SNAPSHOT.jar app.jar

EXPOSE 7070

ENTRYPOINT ["java", "-jar", "app.jar"]

