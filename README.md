<div align="center">

<img width="100%" alt="Sebastian Montes Olivera" src="https://capsule-render.vercel.app/api?type=waving&color=0:1e3a8a,100:0e7490&height=190&section=header&text=Sebastian%20Montes%20Olivera&fontSize=40&fontColor=ffffff&fontAlignY=40&desc=Desarrollador%20Backend%20Junior%20%C2%B7%20Java%20%C2%B7%20Spring%20Boot%20%C2%B7%20APIs%20REST&descAlignY=62&descSize=17" />

</div>

## Perfil profesional

- Estudiante de quinto semestre de Tecnología en Desarrollo de Software en la Fundación Universitaria Tecnológico Comfenalco, con promedio acumulado superior a 4.2 / 5.0 y graduación prevista en junio de 2027.
- Enfoque en desarrollo backend con Java y Spring Boot: diseño de APIs REST, autenticación con Spring Security y JWT, y modelado de bases de datos relacionales y no relacionales.
- Aplicación de Arquitectura Limpia, Arquitectura Hexagonal y principios SOLID en proyectos académicos, de equipo y en producción.
- Ubicación: Cartagena de Indias, Colombia, con disponibilidad remota o híbrida.
- Busca una práctica como Backend Junior, con aval de la universidad para iniciarla de inmediato.

## Arquitectura y principios de diseño

El código se organiza para que el dominio no dependa de la infraestructura y para que esa separación pueda comprobarse con pruebas automáticas.

| Enfoque | Aplicación |
| --- | --- |
| **Arquitectura Limpia y Hexagonal** | Backend de AguaVigía CTG estructurado en puertos y adaptadores, con las reglas de dependencia validadas con ArchUnit. |
| **CQRS** | NexaSaaS separa escritura y consulta: PostgreSQL sincroniza con Elasticsearch de forma asíncrona mediante eventos de dominio. |
| **Multi-tenancy** | NexaSaaS aísla los datos por inquilino con filtro por fila en Hibernate, verificado con pruebas de integración. |
| **RAG con tolerancia a fallos** | MentorBot responde solo con el contenido de la clase y conmuta entre varios proveedores de LLM ante fallos. |
| **POO y SOLID** | Base común de todos los proyectos: responsabilidades acotadas, dependencias hacia abstracciones y código fácil de probar. |

## Tecnologías

**Lenguaje y framework**

<img src="https://skillicons.dev/icons?i=java,spring" alt="Java y Spring Boot" />

**Persistencia**

<img src="https://skillicons.dev/icons?i=postgres,mysql,mongodb,redis" alt="PostgreSQL, MySQL, MongoDB y Redis" />

**Calidad y entrega**

<img src="https://skillicons.dev/icons?i=docker,githubactions,maven" alt="Docker, GitHub Actions y Maven" />

**Herramientas**

<img src="https://skillicons.dev/icons?i=git,github,postman,vscode" alt="Git, GitHub, Postman y Visual Studio Code" />

Además: Spring Data JPA (Hibernate), Spring Security (JWT), Flyway, JUnit 5, Mockito, Testcontainers, Swagger/OpenAPI y Gradle.

## Proyectos destacados

### MentorBot · Plataforma educativa con IA en producción

Chatbot académico que responde únicamente con el contenido de la clase. Desarrollado durante una pasantía de investigación del Programa Delfín (Instituto Tecnológico de Colima, México). Estuve a cargo del backend.

- Tutor virtual con arquitectura RAG: procesa el PDF de la clase, genera embeddings y responde con un LLM, con control de acceso por roles.
- Despliegue en producción con PostgreSQL y pgvector, y un pool de LLM con conmutación ante fallos.
- Detección temprana de deserción escolar: notifica al docente por correo tras 15 días de inactividad.
- Integración continua con GitHub Actions y reconocimiento por destacada participación (Universidad Autónoma de Nayarit).

**Stack:** Java, Spring Boot, PostgreSQL, pgvector · [Ver aplicación](https://mentorbot-chi.vercel.app)

### NexaSaaS · API cloud multi-tenant para e-commerce

Proyecto personal con Arquitectura Hexagonal.

- API REST multi-inquilino con aislamiento por fila y pruebas que lo verifican.
- Búsqueda con CQRS y sincronización asíncrona hacia Elasticsearch mediante eventos de dominio.
- Pagos con Stripe, carrito de compras en Redis y 18 migraciones con Flyway.

**Stack:** Java 21, Spring Boot, PostgreSQL, Redis, Docker · [Ver repositorio](https://github.com/SebastianMontes-Dev/nexasaas-multitenant-api)

### AguaVigía CTG · Monitoreo del acueducto de Cartagena

Proyecto en equipo. Plataforma que compara los avisos oficiales de cortes de agua con los reportes de los vecinos. Participé en la mayor parte del backend.

- Arquitectura Limpia y Hexagonal, validada con ArchUnit.
- Índice de Cumplimiento con MongoDB (consultas geoespaciales) y copia analítica sincronizada en PostgreSQL.
- API documentada en OpenAPI (87 operaciones) y 6 workflows de CI.

**Stack:** Java 21, Spring Boot, MongoDB, PostgreSQL, Docker · [Ver repositorio](https://github.com/SebastianMontes-Dev/aguavigia-ctg-monitoreo-acueducto)

## Formación y certificaciones

- **Tecnología en Desarrollo de Software** · Fundación Universitaria Tecnológico Comfenalco, Cartagena (5.º semestre, graduación prevista en junio de 2027).
- **Tecnólogo en Análisis y Desarrollo de Software** · SENA, modalidad virtual (diciembre de 2026 a diciembre de 2029, en curso).
- **Oracle Cloud Infrastructure 2025 Certified AI Foundations Associate** · octubre de 2025, vigente hasta 2027.

## Contacto

<a href="https://www.linkedin.com/in/sebastianmontesolivera"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="mailto:sebastianmontesolivera@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Correo electrónico" /></a>

## Actividad en GitHub

<p align="center">
  <img src="./github-metrics.svg" alt="Calendario isométrico de contribuciones de Sebastian Montes" />
</p>
