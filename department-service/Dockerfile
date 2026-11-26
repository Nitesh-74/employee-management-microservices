FROM eclipse-temurin:21-jre

WORKDIR /app

COPY target/department-service-0.0.1-SNAPSHOT.jar department-service.jar

EXPOSE 8083

ENTRYPOINT ["java", "-jar", "department-service.jar"]