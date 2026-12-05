# Travelo · Flight booking

A React client searches flights, displays seats, and submits reservations to a Spring Boot API backed by MySQL. This repository also includes the GitLab CI configuration and container build files.

## Getting started

Use JDK 21, Node.js 22, npm, Docker and a POSIX shell. Start a fresh local MySQL database and use its application credentials for Spring Boot.

```sh
git clone https://github.com/Mount1ssir/dev.git
cd dev
export MYSQL_PASSWORD="$(openssl rand -hex 20)"
docker run -d --name travelo-local-db -p 127.0.0.1:3306:3306 \
  -e MYSQL_DATABASE=travelo_db -e MYSQL_USER=travelo_app \
  -e MYSQL_PASSWORD -e MYSQL_RANDOM_ROOT_PASSWORD=yes mysql:8.0
export SPRING_DATASOURCE_URL='jdbc:mysql://localhost:3306/travelo_db?allowPublicKeyRetrieval=true&useSSL=false'
export SPRING_DATASOURCE_USERNAME=travelo_app SPRING_DATASOURCE_PASSWORD="$MYSQL_PASSWORD"
cd travelo_backend
# Wait until docker logs travelo-local-db reports ready for connections.
sh mvnw spring-boot:run
```

Check http://localhost:8080/api/hello. In a second terminal, open `travelo_frontend/`, run `npm ci`, then `npm start`. The React development server normally opens http://localhost:3000.

For a local-only booking session, change `http://backend.exam.local` to `http://localhost:8080` in `travelo_frontend/src/pages/BookingPage.jsx` and `Flights.jsx`, and set the allowed origin in `travelo_backend/src/main/java/com/example/travelo_backend/config/WebConfig.java` to `http://localhost:3000`. Restart the API after the change. An empty database needs flight and seat records before a search can return bookable flights.
