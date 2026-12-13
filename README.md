# hello-server

Servidor mínimo de ejecución del lado del servidor (DWES UD1). Extensión TDD con endpoint `GET /api/info`.

## Versiones

- Java 25.0.4.1
- Apache Maven Wrapper 3.9.11
- Spring Boot 4.0.5

## Comandos

Comprobar línea base y ejecutar pruebas:

```bash
./mvnw --version
./mvnw test
```

Resultado: **4 pruebas, 0 fallos, 0 errores, BUILD SUCCESS**.

Arrancar la aplicación y consultar el endpoint:

```bash
./mvnw spring-boot:run
curl --include http://localhost:8080/api/info
```

## Salida HTTP (`curl --include http://localhost:8080/api/info`)

```
HTTP/1.1 200
Content-Type: application/json
Content-Length: 67
Date: Sun, 13 Dec 2026 10:32:28 GMT

{"purpose":"observe-server-execution","application":"hello-server"}
```

## Recorrido de la petición

1. **Tomcat embebido** escucha en el puerto 8080 y recibe la petición HTTP entrante.
2. **Spring MVC** (`DispatcherServlet`) despacha la petición al controlador `HelloController` basándose en el mapping `@GetMapping("/api/info")`.
3. **`HelloController.info()`** devuelve un `Map<String, String>` con las claves `application` y `purpose`.
4. **Conversor JSON** (`MappingJackson2HttpMessageConverter` de Spring) serializa ese mapa a texto JSON y lo escribe en el cuerpo de la respuesta HTTP con `Content-Type: application/json`.

## Por qué el mapa Java no se envía como objeto Java por la red

Por la red solo viajan **bytes**, no objetos Java. El servidor serializa el `Map<String, String>` a una representación de texto JSON (`{"purpose":"...","application":"..."}`) y lo envía como cuerpo de la respuesta HTTP. El cliente recibe ese texto JSON y, si lo desea, puede deserializarlo a un objeto en su propio lenguaje. El objeto Java vive únicamente dentro de la JVM del servidor; lo que circula por la red es su representación serializada.

## Entrega

- Commit 1: línea base del proyecto.
- Commit 2: RED, prueba `GET /api/info`.
- Commit 3: GREEN, implementación mínima en `HelloController`.
- `target/`, `.idea/` y otros artefactos no se entregan.
