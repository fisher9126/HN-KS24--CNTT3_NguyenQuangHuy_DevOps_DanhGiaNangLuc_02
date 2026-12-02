FROM gradle:8.10-jdk17 AS build
WORKDIR /src
COPY . .
RUN gradle bootJar --no-daemon -x test

FROM eclipse-temurin:17-jre-alpine
RUN addgroup -S shop && adduser -S shop -G shop
WORKDIR /app
COPY --from=build /src/build/libs/shoplite.jar app.jar
USER shop
EXPOSE 8080
ENTRYPOINT ["java","-jar","app.jar"]