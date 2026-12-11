# Extensión TDD de Hello Server

Nuevo endpoint `GET /api/info` en `HelloController`.

## Versiones

| Componente | Versión |
|---|---|
| Java | OpenJDK/Oracle JDK 25.0.1 |
| Maven Wrapper | Apache Maven 3.9.11 |
| Spring Boot | 4.0.5 |
| Sistema | Windows 11 (PowerShell) |

## Comandos

```powershell
.\mvnw.cmd --version
.\mvnw.cmd test                                          # línea base: 3 pruebas verdes
.\mvnw.cmd test '-Dtest=HelloControllerTest#exposesInfo' # RED
.\mvnw.cmd test                                          # GREEN: 4 pruebas verdes
.\mvnw.cmd spring-boot:run
curl.exe --include http://localhost:8080/api/info
```

## Commits

- `<hash>` RED: prueba GET /api/info
- `fd18b42` GREEN: implementa GET /api/info

## Incremento 1: prueba roja

La prueba `exposesInfo()` exige estado `200`, `Content-Type` compatible con JSON, `application = hello-server` y `purpose = observe-server-execution`.

```text
MockHttpServletResponse:
           Status = 404
    Error message = No static resource api/info.
[ERROR] HelloControllerTest.exposesInfo:45 Status expected:<200> but was:<404>
[ERROR] Tests run: 4, Failures: 1, Errors: 0, Skipped: 0
```

El código compila. Da 404 porque ningún controlador atiende `/api/info` y Spring lo trata como un recurso inexistente.

## Incremento 2: implementación mínima

Se añade a `HelloController` un único método `info()` anotado con `@GetMapping("/api/info")` que devuelve un `Map` con las dos claves.
```text
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0
[INFO] BUILD SUCCESS
```

## Incremento 3: evidencia HTTP

```http
HTTP/1.1 200
Content-Type: application/json
Content-Length: 67
Date: Fri, 11 Dec 2026 02:32:36 GMT

{"application":"hello-server","purpose":"observe-server-execution"}
```

La salida no contiene cookies, tokens ni rutas personales. Tomcat no envía la frase `OK` tras el código; desde HTTP/1.1 es opcional y codigo 200.
## Recorrido de la petición

```text
curl -> Tomcat embebido -> DispatcherServlet -> HelloController.info() -> conversor JSON (Jackson) -> respuesta HTTP
```

1. **Tomcat embebido** escucha en el puerto 8080 dentro del mismo proceso Java que arrancó `spring-boot:run`. Acepta la conexión TCP, lee los bytes de la petición y los convierte en un objeto `HttpServletRequest`.
2. **DispatcherServlet** es el servlet frontal de Spring MVC. Busca qué método está mapeado a `GET /api/info` y encuentra `HelloController.info()`.
3. **HelloController.info()** se ejecuta y devuelve un `Map<String, String>`. Como la clase es `@RestController`, ese valor de retorno es el cuerpo de la respuesta y no el nombre de una vista.
4. **Conversor JSON**: Spring elige un `HttpMessageConverter` según el tipo devuelto y la cabecera `Accept` del cliente. Para un `Map` usa el conversor JSON de Jackson, que lo serializa a texto y fija `Content-Type: application/json`.
5. Tomcat escribe la línea de estado, las cabeceras y el cuerpo en el socket y el cliente los recibe.

### Por qué no viaja el mapa Java

Un `Map` es un objeto que solo existe en la memoria de la JVM del servidor: referencias, clases y estructura interna que no tienen sentido fuera de ese proceso. HTTP transporta bytes, así que el servidor envía una **representación** del recurso en un formato acordado. El conversor serializa el mapa a JSON y `Content-Type` dice al cliente cómo interpretarlo. El cliente (curl, un navegador o un programa en otro lenguaje) no necesita Java ni conoce `HelloController`: solo recibe texto JSON.
