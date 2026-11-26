
FROM eclipse-temurin:21-jre

WORKDIR /app

COPY target/employee-service-0.0.1-SNAPSHOT.jar employee-service.jar

EXPOSE 8084

ENV SPRING_PROFILES_ACTIVE=docker

ENTRYPOINT ["java", "-jar", "employee-service.jar"]
