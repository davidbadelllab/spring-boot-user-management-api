# 🍃 Spring Boot User Management API

[![Java](https://img.shields.io/badge/Java-17+-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)](https://www.oracle.com/java/)
[![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.2+-6DB33F?style=for-the-badge&logo=spring-boot&logoColor=white)](https://spring.io/projects/spring-boot)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15-316192?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Maven](https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apache-maven&logoColor=white)](https://maven.apache.org/)
[![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)
[![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)](LICENSE)

> Enterprise-grade REST API built with Spring Boot 3, implementing layered architecture, JWT authentication, and production-ready features.

---

## 📋 Tabla de Contenidos

- [Descripción](#-descripción)
- [Características](#-características)
- [Arquitectura](#-arquitectura)
- [Tecnologías](#-tecnologías)
- [Instalación](#-instalación)
- [Uso](#-uso)
- [API Endpoints](#-api-endpoints)
- [Testing](#-testing)
- [Seguridad](#-seguridad)
- [Deploy](#-deploy)

---

## 🎯 Descripción

API REST empresarial construida con **Spring Boot 3** y **Java 17**, diseñada siguiendo los principios de **arquitectura por capas**, **SOLID** y mejores prácticas de desarrollo Java empresarial.

### 💼 Contexto Empresarial

Este proyecto demuestra la implementación de un sistema de gestión de usuarios a nivel de producción, aplicando:

- ✅ **Spring Security 6** con JWT para autenticación stateless
- ✅ **Spring Data JPA** con Hibernate para persistencia
- ✅ **Arquitectura en capas** (Controller → Service → Repository)
- ✅ **DTO Pattern** para transferencia de datos
- ✅ **Exception Handling** centralizado
- ✅ **Validación** con Bean Validation (Jakarta Validation)
- ✅ **Logging** estructurado con SLF4J y Logback
- ✅ **Testing** completo con JUnit 5 y Mockito

---

## ✨ Características

### 🔐 Seguridad
- ✅ **JWT Authentication** (Access & Refresh Tokens)
- ✅ **BCrypt Password Encoding**
- ✅ **Role-Based Access Control** (RBAC)
- ✅ **CORS Configuration** personalizable
- ✅ **Method Security** con @PreAuthorize
- ✅ **Security Filter Chain** configurado

### 🏗️ Arquitectura
- ✅ **Layered Architecture** (Presentation → Business → Persistence)
- ✅ **DTO Pattern** para desacoplar capas
- ✅ **Repository Pattern** con Spring Data JPA
- ✅ **Service Layer** para lógica de negocio
- ✅ **Exception Handling** global con @ControllerAdvice
- ✅ **Dependency Injection** nativo de Spring

### 📊 Base de Datos
- ✅ **PostgreSQL** como base de datos principal
- ✅ **Flyway** para migraciones versionadas
- ✅ **JPA/Hibernate** para ORM
- ✅ **Connection Pool** con HikariCP
- ✅ **Auditing** automático (@CreatedDate, @LastModifiedDate)

### 🛠️ DevOps & Testing
- ✅ **JUnit 5** para tests unitarios
- ✅ **Mockito** para mocking
- ✅ **TestContainers** para tests de integración
- ✅ **Spring Boot Test** para tests de API
- ✅ **Docker & Docker Compose** ready
- ✅ **Maven** para gestión de dependencias

### 📚 Documentación
- ✅ **SpringDoc OpenAPI 3** (Swagger UI)
- ✅ **Javadoc** completo
- ✅ **README** detallado
- ✅ **Postman Collection** incluida

---

## 🏛️ Arquitectura

### Estructura del Proyecto

```
spring-boot-user-management-api/
│
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/
│   │   │       └── davidbadell/
│   │   │           └── usermanagement/
│   │   │               ├── UserManagementApplication.java
│   │   │               │
│   │   │               ├── config/               # Configuración
│   │   │               │   ├── SecurityConfig.java
│   │   │               │   ├── OpenApiConfig.java
│   │   │               │   └── JpaConfig.java
│   │   │               │
│   │   │               ├── controller/           # Capa de Presentación
│   │   │               │   ├── AuthController.java
│   │   │               │   └── UserController.java
│   │   │               │
│   │   │               ├── dto/                  # Data Transfer Objects
│   │   │               │   ├── request/
│   │   │               │   │   ├── LoginRequest.java
│   │   │               │   │   ├── RegisterRequest.java
│   │   │               │   │   └── UpdateUserRequest.java
│   │   │               │   └── response/
│   │   │               │       ├── AuthResponse.java
│   │   │               │       ├── UserResponse.java
│   │   │               │       └── ErrorResponse.java
│   │   │               │
│   │   │               ├── entity/               # Entidades JPA
│   │   │               │   ├── User.java
│   │   │               │   └── Role.java
│   │   │               │
│   │   │               ├── repository/           # Capa de Persistencia
│   │   │               │   └── UserRepository.java
│   │   │               │
│   │   │               ├── service/              # Lógica de Negocio
│   │   │               │   ├── AuthService.java
│   │   │               │   ├── UserService.java
│   │   │               │   └── JwtService.java
│   │   │               │
│   │   │               ├── security/             # Seguridad
│   │   │               │   ├── JwtAuthenticationFilter.java
│   │   │               │   ├── JwtTokenProvider.java
│   │   │               │   └── UserDetailsServiceImpl.java
│   │   │               │
│   │   │               ├── exception/            # Manejo de Excepciones
│   │   │               │   ├── GlobalExceptionHandler.java
│   │   │               │   ├── UserNotFoundException.java
│   │   │               │   └── InvalidCredentialsException.java
│   │   │               │
│   │   │               └── util/                 # Utilidades
│   │   │                   └── Constants.java
│   │   │
│   │   └── resources/
│   │       ├── application.yml
│   │       ├── application-dev.yml
│   │       ├── application-prod.yml
│   │       └── db/
│   │           └── migration/
│   │               └── V1__Create_users_table.sql
│   │
│   └── test/
│       └── java/
│           └── com/
│               └── davidbadell/
│                   └── usermanagement/
│                       ├── controller/
│                       │   └── UserControllerTest.java
│                       ├── service/
│                       │   └── UserServiceTest.java
│                       └── integration/
│                           └── UserIntegrationTest.java
│
├── docker/
│   └── Dockerfile
│
├── .gitignore
├── docker-compose.yml
├── pom.xml
└── README.md
```

### 🎨 Diagrama de Arquitectura

```mermaid
graph TB
    subgraph "Client Layer"
        CLIENT[Cliente HTTP/API]
    end

    subgraph "Presentation Layer"
        CONTROLLER[Controllers]
        FILTER[JWT Filter]
    end

    subgraph "Business Layer"
        SERVICE[Services]
        SECURITY[Security Service]
    end

    subgraph "Persistence Layer"
        REPO[Repositories]
        ENTITY[Entities]
    end

    subgraph "Database"
        DB[(PostgreSQL)]
    end

    CLIENT --> FILTER
    FILTER --> CONTROLLER
    CONTROLLER --> SERVICE
    SERVICE --> SECURITY
    SERVICE --> REPO
    REPO --> ENTITY
    ENTITY --> DB

    style CLIENT fill:#61DAFB,stroke:#000,stroke-width:2px
    style CONTROLLER fill:#6DB33F,stroke:#000,stroke-width:2px
    style SERVICE fill:#FF9800,stroke:#000,stroke-width:2px
    style REPO fill:#9C27B0,stroke:#000,stroke-width:2px
    style DB fill:#316192,stroke:#000,stroke-width:2px
```

---

## 🛠️ Tecnologías

### Core Stack

| Tecnología | Versión | Propósito |
|------------|---------|-----------|
| **Java** | 17 | Lenguaje de programación |
| **Spring Boot** | 3.2+ | Framework principal |
| **Spring Security** | 6.2+ | Autenticación y autorización |
| **Spring Data JPA** | 3.2+ | Persistencia de datos |
| **PostgreSQL** | 15 | Base de datos |
| **Flyway** | 10+ | Migraciones de BD |
| **Lombok** | 1.18+ | Reducción de boilerplate |
| **MapStruct** | 1.5+ | Mapeo DTO ↔ Entity |

### Security

| Tecnología | Versión | Propósito |
|------------|---------|-----------|
| **JWT (jjwt)** | 0.12+ | Tokens de autenticación |
| **BCrypt** | - | Hash de contraseñas |
| **Spring Security** | 6.2+ | Framework de seguridad |

### Testing

| Tecnología | Versión | Propósito |
|------------|---------|-----------|
| **JUnit 5** | 5.10+ | Framework de testing |
| **Mockito** | 5.7+ | Mocking |
| **AssertJ** | 3.24+ | Assertions fluidas |
| **TestContainers** | 1.19+ | Tests de integración |
| **H2 Database** | 2.2+ | BD en memoria para tests |

### Documentation

| Tecnología | Versión | Propósito |
|------------|---------|-----------|
| **SpringDoc OpenAPI** | 2.3+ | Generación OpenAPI/Swagger |
| **Javadoc** | - | Documentación de código |

### Build & DevOps

| Tecnología | Versión | Propósito |
|------------|---------|-----------|
| **Maven** | 3.9+ | Gestión de dependencias |
| **Docker** | Latest | Containerización |
| **Docker Compose** | Latest | Orquestación local |

---

## 📦 Instalación

### Prerrequisitos

- **Java 17+** (JDK)
- **Maven 3.9+**
- **PostgreSQL 15+**
- **Docker & Docker Compose** (opcional)

### Opción 1: Instalación Local

```bash
# 1. Clonar repositorio
git clone https://github.com/davidbadelllab/spring-boot-user-management-api.git
cd spring-boot-user-management-api

# 2. Configurar base de datos PostgreSQL
# Crear base de datos
createdb usermanagement

# 3. Configurar application.yml
# Editar src/main/resources/application.yml con tus credenciales

# 4. Compilar proyecto
mvn clean install

# 5. Ejecutar aplicación
mvn spring-boot:run

# La API estará disponible en: http://localhost:8080
# Swagger UI: http://localhost:8080/swagger-ui.html
```

### Opción 2: Con Docker

```bash
# 1. Clonar repositorio
git clone https://github.com/davidbadelllab/spring-boot-user-management-api.git
cd spring-boot-user-management-api

# 2. Construir y ejecutar con Docker Compose
docker-compose up --build

# La API estará disponible en: http://localhost:8080
# PostgreSQL: localhost:5432
```

---

## 🚀 Uso

### Acceso a Documentación

Una vez iniciada la aplicación:

- **Swagger UI**: http://localhost:8080/swagger-ui.html
- **OpenAPI JSON**: http://localhost:8080/v3/api-docs
- **Health Check**: http://localhost:8080/actuator/health

### Ejemplo de Uso con cURL

```bash
# 1. Registrar usuario
curl -X POST http://localhost:8080/api/v1/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "username": "john.doe",
    "email": "john@example.com",
    "password": "SecurePass123!",
    "firstName": "John",
    "lastName": "Doe"
  }'

# 2. Login
curl -X POST http://localhost:8080/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "john@example.com",
    "password": "SecurePass123!"
  }'

# Respuesta incluye accessToken y refreshToken

# 3. Obtener perfil (autenticado)
curl -X GET http://localhost:8080/api/v1/users/me \
  -H "Authorization: Bearer {accessToken}"

# 4. Actualizar perfil
curl -X PUT http://localhost:8080/api/v1/users/me \
  -H "Authorization: Bearer {accessToken}" \
  -H "Content-Type: application/json" \
  -d '{
    "firstName": "John Updated",
    "lastName": "Doe"
  }'
```

---

## 📡 API Endpoints

### Autenticación

| Método | Endpoint | Descripción | Auth |
|--------|----------|-------------|------|
| POST | `/api/v1/auth/register` | Registrar nuevo usuario | No |
| POST | `/api/v1/auth/login` | Iniciar sesión | No |
| POST | `/api/v1/auth/refresh` | Refrescar access token | Refresh Token |
| POST | `/api/v1/auth/logout` | Cerrar sesión | Sí |

### Usuarios

| Método | Endpoint | Descripción | Auth |
|--------|----------|-------------|------|
| GET | `/api/v1/users/me` | Obtener perfil actual | Sí |
| PUT | `/api/v1/users/me` | Actualizar perfil | Sí |
| DELETE | `/api/v1/users/me` | Eliminar cuenta | Sí |
| GET | `/api/v1/users` | Listar usuarios (admin) | Admin |
| GET | `/api/v1/users/{id}` | Obtener usuario por ID (admin) | Admin |
| DELETE | `/api/v1/users/{id}` | Eliminar usuario (admin) | Admin |

### Ejemplos de Request/Response

#### POST `/api/v1/auth/register`

**Request:**
```json
{
  "username": "john.doe",
  "email": "john@example.com",
  "password": "SecurePass123!",
  "firstName": "John",
  "lastName": "Doe"
}
```

**Response (201 Created):**
```json
{
  "id": 1,
  "username": "john.doe",
  "email": "john@example.com",
  "firstName": "John",
  "lastName": "Doe",
  "roles": ["USER"],
  "enabled": true,
  "createdAt": "2025-12-07T10:30:00Z"
}
```

#### POST `/api/v1/auth/login`

**Request:**
```json
{
  "email": "john@example.com",
  "password": "SecurePass123!"
}
```

**Response (200 OK):**
```json
{
  "accessToken": "eyJhbGciOiJIUzUxMiJ9...",
  "refreshToken": "eyJhbGciOiJIUzUxMiJ9...",
  "tokenType": "Bearer",
  "expiresIn": 3600
}
```

---

## 🧪 Testing

### Ejecutar Tests

```bash
# Todos los tests
mvn test

# Tests unitarios
mvn test -Dtest=**/*Test

# Tests de integración
mvn test -Dtest=**/*IntegrationTest

# Con cobertura
mvn test jacoco:report

# Ver reporte de cobertura
# target/site/jacoco/index.html
```

### Estructura de Tests

```java
// Test Unitario de Servicio
@ExtendWith(MockitoExtension.class)
class UserServiceTest {

    @Mock
    private UserRepository userRepository;

    @InjectMocks
    private UserService userService;

    @Test
    void whenCreateUser_thenUserIsCreated() {
        // Given
        RegisterRequest request = new RegisterRequest();
        request.setEmail("test@example.com");
        request.setPassword("password");

        User user = new User();
        when(userRepository.save(any(User.class))).thenReturn(user);

        // When
        UserResponse response = userService.createUser(request);

        // Then
        assertThat(response).isNotNull();
        verify(userRepository, times(1)).save(any(User.class));
    }
}
```

```java
// Test de Integración con TestContainers
@SpringBootTest
@Testcontainers
class UserIntegrationTest {

    @Container
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:15-alpine");

    @Autowired
    private TestRestTemplate restTemplate;

    @Test
    void whenRegisterUser_thenUserIsCreatedInDatabase() {
        RegisterRequest request = new RegisterRequest();
        request.setEmail("integration@test.com");
        request.setPassword("password");

        ResponseEntity<UserResponse> response = restTemplate.postForEntity(
            "/api/v1/auth/register",
            request,
            UserResponse.class
        );

        assertThat(response.getStatusCode()).isEqualTo(HttpStatus.CREATED);
        assertThat(response.getBody()).isNotNull();
    }
}
```

---

## 🔐 Seguridad

### JWT Authentication Flow

```mermaid
sequenceDiagram
    participant Client
    participant Filter
    participant Controller
    participant Service
    participant DB

    Client->>Filter: Request + JWT Token
    Filter->>Filter: Validate JWT
    Filter->>Service: Get User Details
    Service->>DB: Find User
    DB-->>Service: User Data
    Service-->>Filter: UserDetails
    Filter->>Controller: Authenticated Request
    Controller->>Service: Business Logic
    Service->>DB: CRUD Operations
    DB-->>Service: Data
    Service-->>Controller: Response
    Controller-->>Client: JSON Response
```

### Configuración de Seguridad

```java
@Configuration
@EnableWebSecurity
@EnableMethodSecurity
public class SecurityConfig {

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        http
            .csrf(csrf -> csrf.disable())
            .cors(cors -> cors.configurationSource(corsConfigurationSource()))
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/api/v1/auth/**").permitAll()
                .requestMatchers("/swagger-ui/**", "/v3/api-docs/**").permitAll()
                .requestMatchers("/actuator/health").permitAll()
                .requestMatchers("/api/v1/admin/**").hasRole("ADMIN")
                .anyRequest().authenticated()
            )
            .sessionManagement(session -> session
                .sessionCreationPolicy(SessionCreationPolicy.STATELESS)
            )
            .addFilterBefore(jwtAuthenticationFilter, UsernamePasswordAuthenticationFilter.class);

        return http.build();
    }
}
```

### Protección de Endpoints

```java
@RestController
@RequestMapping("/api/v1/admin")
@PreAuthorize("hasRole('ADMIN')")
public class AdminController {

    @GetMapping("/users")
    public List<UserResponse> getAllUsers() {
        // Solo accesible para ADMIN
    }

    @DeleteMapping("/users/{id}")
    public void deleteUser(@PathVariable Long id) {
        // Solo accesible para ADMIN
    }
}
```

---

## 🐳 Docker

### Dockerfile

```dockerfile
FROM eclipse-temurin:17-jdk-alpine AS build
WORKDIR /app
COPY pom.xml .
COPY src ./src
RUN ./mvnw clean package -DskipTests

FROM eclipse-temurin:17-jre-alpine
WORKDIR /app
COPY --from=build /app/target/*.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```

### Docker Compose

```yaml
version: '3.8'

services:
  postgres:
    image: postgres:15-alpine
    environment:
      POSTGRES_DB: usermanagement
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data

  app:
    build: .
    ports:
      - "8080:8080"
    environment:
      SPRING_DATASOURCE_URL: jdbc:postgresql://postgres:5432/usermanagement
      SPRING_DATASOURCE_USERNAME: postgres
      SPRING_DATASOURCE_PASSWORD: postgres
    depends_on:
      - postgres

volumes:
  postgres_data:
```

---

## 📈 Mejores Prácticas Implementadas

### 🎯 SOLID Principles

- ✅ **Single Responsibility**: Cada clase tiene una única responsabilidad
- ✅ **Open/Closed**: Abierto para extensión, cerrado para modificación
- ✅ **Liskov Substitution**: Uso de interfaces y herencia adecuada
- ✅ **Interface Segregation**: Interfaces específicas y cohesivas
- ✅ **Dependency Inversion**: Inyección de dependencias con Spring

### 🔒 Seguridad

- ✅ Contraseñas hasheadas con BCrypt (factor 10)
- ✅ JWT con firma HMAC-SHA512
- ✅ Tokens con expiración configurable
- ✅ Validación de entrada con Bean Validation
- ✅ CORS configurado adecuadamente
- ✅ SQL Injection prevention con JPA/Hibernate

### 📊 Base de Datos

- ✅ Migraciones versionadas con Flyway
- ✅ Auditing automático (@CreatedDate, @LastModifiedDate)
- ✅ Índices en campos críticos
- ✅ Connection pooling con HikariCP
- ✅ Lazy loading configurado

### 🧪 Testing

- ✅ Test coverage > 80%
- ✅ Tests unitarios con Mockito
- ✅ Tests de integración con TestContainers
- ✅ Assertions con AssertJ

---

## 🗺️ Roadmap

- [ ] Implementar refresh token rotation
- [ ] Agregar OAuth2 (Google, GitHub)
- [ ] Implementar rate limiting
- [ ] Agregar Redis para caché
- [ ] WebSocket para notificaciones en tiempo real
- [ ] Sistema de roles y permisos granulares
- [ ] Auditoría completa de cambios
- [ ] Integración con Prometheus/Grafana

---

## 🤝 Contribuir

Las contribuciones son bienvenidas. Por favor:

1. Fork el proyecto
2. Crea tu feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit tus cambios (`git commit -m 'Add: Amazing feature'`)
4. Push al branch (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request

---

## 📄 Licencia

Este proyecto está bajo la Licencia MIT. Ver archivo `LICENSE` para más detalles.

---

## 👨‍💻 Autor

**David Badell** - Arquitecto de Software Senior
- GitHub: [@davidbadelllab](https://github.com/davidbadelllab)
- Email: davidbadell42@gmail.com

Proyecto desarrollado aplicando:
- ✅ Spring Boot 3 Best Practices
- ✅ Enterprise Java Patterns
- ✅ Clean Code Principles
- ✅ SOLID Principles
- ✅ Security Best Practices

---

<div align="center">

**⭐ Si te gustó este proyecto, dale una estrella en GitHub ⭐**

![Java](https://img.shields.io/badge/Java-17-ED8B00?style=for-the-badge&logo=openjdk)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.2-6DB33F?style=for-the-badge&logo=spring-boot)
![Production Ready](https://img.shields.io/badge/Production-Ready-00C853?style=for-the-badge)

</div>
