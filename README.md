<img src="assets/terminal.svg" alt="Terminal: whoami → Joan Perez Alvarado, AI Solution Architect y Tech Lead, construyendo Fuentia (fuentia.app)" width="100%">

```console
$ cat about.txt
```

Diseño y construyo productos con IA de punta a punta, desde la arquitectura hasta el despliegue: RAG, aplicaciones con LLM, APIs y microservicios. Lidero equipos técnicos en proyectos de transformación digital.

```console
$ cat fuentia/features.diff
```

```diff
+ respuestas con citas · búsqueda híbrida (pgvector + full-text, RRF)
+ el servidor valida cada cita: el modelo no inventa fuentes
+ aislamiento entre clientes · Postgres RLS, keys por notebook, tests en CI
+ widget embebible · Preact en Shadow DOM, ~13 KB, streaming SSE
+ tiendas online · catálogos por API y recomendaciones en carrusel
+ producción propia · Docker, Caddy, CD con GitHub Actions, backups
```

> [!TIP]
> **[fuentia.app](https://fuentia.app)**: asistentes RAG que cada cliente integra en su web con un widget, o por API.

```console
$ cat ~/.stack.yml
```

```yaml
ai:         [RAG, embeddings, LLM multi-proveedor, validación de citas en servidor]
backend:    [Node.js, TypeScript, NestJS, Express, Hono, PHP/Laravel, Java/Spring Boot]
frontend:   [React, Preact, Angular, React Native + Expo]
data:       [PostgreSQL, pgvector, MongoDB, MySQL, Redis, RabbitMQ, Elasticsearch]
platform:   [Docker, Kubernetes, Nginx, Caddy, GitHub Actions]
identity:   [OAuth 2.0, OIDC, SCIM, Microsoft Entra ID]
```

```console
$ ls -t ~/public
```

| repo | qué es |
|---|---|
| [`./nodejs-mvc`](https://github.com/joanjpx/nodejs-mvc) `★40` | Boilerplate MVC con Node.js, Express, MongoDB y JWT |
| [`./spring-microservices`](https://github.com/joanjpx/spring-microservices) | Curso de microservicios con Spring Boot |
| [`./nest-eureka-microservices`](https://github.com/joanjpx/nest-eureka-microservices) | Microservicios con NestJS y Spring Cloud Netflix Eureka |
| [`./scim-tests`](https://github.com/joanjpx/scim-tests) | Servidor SCIM 2.0 simulado para probar el aprovisionamiento con Microsoft Entra ID |
| [`./rabbit-redis-php`](https://github.com/joanjpx/rabbit-redis-php) | Ejemplo de PHP con Redis y RabbitMQ en Docker |

```console
$ echo $NOTE
# muchos repos públicos son cursos y experimentos; el trabajo de producción vive en privado
```
