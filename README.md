# ServerMHTTP

HTTPS server built from scratch in Java using sockets (no web framework). Handles routing, static files, simple templating, JSON endpoints, and request logging.

## Features

- HTTPS listener via `SSLServerSocket` (Java KeyStore)
- Request routing with method-aware handlers (including 400/404/405/204 responses)
- Static file serving with MIME type detection
- Simple HTML templating (`{{variable}}` replacement)
- JSON request/response helpers
- Rotating request logs
- Basic client handler and response caching

## Project layout

- `src/main/java/org/example/HttpSServer.java` — HTTPS server entry point
- `src/main/java/org/example/Router.java` — route registration/dispatch
- `src/main/java/org/example/StaticFileHandler.java` — static file serving
- `src/main/java/org/example/ApiHandlerV1.java` — JSON/API handler
- `src/main/java/org/example/TemplatingEngine.java` — HTML templating
- `src/main/resources/static/` — static pages and error pages

## Run locally

This project expects a local Java KeyStore for TLS. **Do not commit keystores or private keys.**

1. Generate a local development keystore:
   ```bash
   keytool -genkeypair -alias localdev -keyalg RSA -keysize 2048 \
     -storetype PKCS12 -keystore src/main/resources/keystore.p12 \
     -validity 365 -storepass changeit -dname "CN=localhost"
   ```
2. Build:
   ```bash
   mvn clean package
   ```
3. Run the server (from your IDE or with `mvn exec:java` / `java -cp target/classes ...`).

## Notes

- Built as a networking/systems exercise to understand HTTP handling below the framework level.
- The committed demo keystore was removed from the repository; generate your own local keystore as shown above.
