# --- Stage 1: build the jar ---

# Start from an image with Maven and Java 17
FROM maven:3.9-eclipse-temurin-17 AS build
# Work inside the /app folder
WORKDIR /app
# Copy the dependency list first, so Docker can cache the download
COPY pom.xml ./
# Download the dependencies
RUN mvn -B dependency:go-offline
# Copy the code
COPY src ./src
# Package the app into a .jar, skipping tests
RUN mvn -B package -DskipTests

# --- Stage 2: run the jar ---

# Start fresh from a small image that can only run Java
FROM eclipse-temurin:17-jre-alpine
# Install the latest security updates
RUN apk upgrade --no-cache
# Create a normal user without admin rights
RUN adduser -S app
# Work inside the /app folder
WORKDIR /app
# Copy only the jar from stage 1
COPY --from=build /app/target/*.jar app.jar
# Run as that user instead of root
USER app
# Document that the app listens on port 8081
EXPOSE 8081
# Check regularly that the app is healthy
HEALTHCHECK --interval=30s --timeout=3s --start-period=60s CMD wget -q -O /dev/null http://127.0.0.1:8081/actuator/health || exit 1
# Start the app when the container starts
ENTRYPOINT ["java", "-jar", "app.jar"]
