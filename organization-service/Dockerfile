FROM eclipse-temurin:21-jre

WORKDIR /app

COPY target/organization-service-0.0.1-SNAPSHOT.jar organization-service.jar

EXPOSE 8086

ENTRYPOINT ["java", "-jar", "organization-service.jar"]