FROM maven:3.10.2-eclipse-temurin-25 AS build
WORKDIR /app
COPY pom.xml .
RUN --mount=type=cache,target=/root/.m2 mvn dependency:resolve
COPY src ./src
RUN --mount=type=cache,target=/root/.m2 mvn package

FROM eclipse-temurin:25-jre
WORKDIR /app
COPY --from=build /app/target/worker-jar-with-dependencies.jar .
CMD ["java", "-jar", "worker-jar-with-dependencies.jar"]
