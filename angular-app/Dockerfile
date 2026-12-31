# --- Stage 1: build the Angular app ---

# Start from a small Linux image with Node 18
FROM node:18-alpine AS build
# Work inside the /app folder
WORKDIR /app
# Copy the dependency list first, so Docker can cache the install
COPY package*.json ./
# Install the dependencies
RUN npm install
# Copy the rest of the code
COPY . .
# Build the app into dist/angular-app
RUN npm run build

# --- Stage 2: serve the built files ---

# Start fresh from a small nginx web server image
FROM nginx:stable-alpine
# Use our nginx settings
COPY nginx.conf /etc/nginx/nginx.conf
# Copy only the built files from stage 1
COPY --from=build /app/dist/angular-app /usr/share/nginx/html
# Document that the container listens on port 80
EXPOSE 80
