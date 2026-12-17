# Nicolás J. Regueira G. {Nr}
### Infraestructura · Desarrollo · Cloud

Hola, bienvenido a este repositorio. Mi historia en la tecnología no empezó frente a un editor de código, sino desarmando ordenadores, configurando redes y asegurando que los equipos y sistemas de empresas funcionaran sin fallar.

Durante mucho tiempo, programar fue mi hobby: hacía proyectos que vivían guardados en mi disco local, impulsado por las ganas de entender cómo funcionaban las cosas por dentro. Con los años decidí dar el salto formal al desarrollo de software y la arquitectura cloud para llevar ideas desde cero hasta producción.

Así nació este GitHub: mi espacio para construir proyectos propios y resolver desafíos reales, evitando el clásico "copiar y pegar tutoriales" para inflar un perfil. Mi ruta técnica fue sumando piezas con intención:
* **El inicio:** HTML, CSS, JavaScript y React para dominar el frontend interactivo.
* **La evolución Full Stack:** Node.js, Express y bases de datos relacionales para construir servicios completos.
* **La consolidación backend:** Java 21 y Spring Boot 3 con foco en arquitectura, buenas prácticas y TDD.
* **El ecosistema Cloud & Contact Center:** **AWS Certified Cloud Practitioner**, arquitectura serverless (S3 + CloudFront, Lambda, API Gateway, DynamoDB), observabilidad en CloudWatch y soluciones conversacionales con **Amazon Connect + Amazon Lex V2**, además de Google Cloud (Infraestructura Core), cerrando el círculo entre el código y la infraestructura donde vive.

Paralelamente, entiendo que la tecnología no vive aislada del negocio ni de los equipos: se necesita **Gestión de Proyectos de Google** (Agile / Scrum), formación en negociación **ESADE**, y mantengo un entrenamiento constante en **inglés para la industria IT**.

Si estás por acá, siéntete libre de explorar mis repositorios, revisar el código o ver las arquitecturas en las que he estado trabajando.

<div align="left">

[![Portafolio Web](https://img.shields.io/badge/Portafolio-CloudFront-0F172A?style=flat-square&logo=amazonwebservices&logoColor=FF9900)](https://d7htq4ouip6c.cloudfront.net/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Nicolás_Regueira-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/nregueira)
[![Credly Badges](https://img.shields.io/badge/Credly-Insignias_Verificadas-FF6B00?style=flat-square&logo=credly&logoColor=white)](https://www.credly.com/users/nicolas-j-regueira-g/badges/credly)
[![AWS Skill Builder](https://img.shields.io/badge/AWS-Skill_Builder-232F3E?style=flat-square&logo=amazonwebservices&logoColor=FF9900)](https://skillsprofile.skillbuilder.aws/user/nregueira/certification-badges)
[![Email](https://img.shields.io/badge/Email-regueira2010%40gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:regueira2010@gmail.com)

</div>

---

### Mis Tres Pilares

```text
┌─────────────────────────┬─────────────────────────┬─────────────────────────┐
│     INFRAESTRUCTURA     │       DESARROLLO        │          CLOUD          │
├─────────────────────────┼─────────────────────────┼─────────────────────────┤
│ • +10 años en soporte TI│ • Java 21 / Spring Boot │ • AWS Cloud Practitioner│
│ • Hardware & Redes      │ • React 19 / TypeScript │ • Amazon Connect & Lex  │
│ • Linux & Windows       │ • Node.js / Express     │ • S3 / CloudFront / IAM │
│ • Continuidad operativa │ • PostgreSQL / TDD      │ • Serverless & Docker   │
└─────────────────────────┴─────────────────────────┴─────────────────────────┘
```

<div align="left">

![Java](https://img.shields.io/badge/Java_21-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot_3-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-FF9900?style=flat-square&logo=amazonwebservices&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![React](https://img.shields.io/badge/React_19-61DAFB?style=flat-square&logo=react&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)

</div>

---

### Proyectos en los que he estado trabajando

#### Conecta Company — Solución Omnicanal de Chat (Amazon Connect + Lex V2)
> **Implementación End-to-End de Contact Center en la nube sobre AWS (`us-east-1`)**
* **La idea:** Construir desde cero un canal de atención por chat web en español latinoamericano (`es_419`) con enrutamiento inteligente por lenguaje natural, manejo controlado de errores y observabilidad operativa.
* **Qué implementé:**
  * Sitio web estático en **Amazon S3** integrado con el **Communication Widget** de Amazon Connect.
  * Bot NLU en **Amazon Lex V2** (`es_419`) con 10 intenciones personalizadas (6 rutas principales y 4 de submenús) + `FallbackIntent`, calibrado con umbral de confianza `0.90` y versionado con alias `live`.
  * **Contact Flow** con atributo de idioma (`System.Language = es-419`), submenús de segundo nivel, control de reintentos (`Loop = 2`), `Chat timeout` de 60 segundos y transferencia a `BasicQueue` / **CCP**.
  * Depuración en vivo con **CloudWatch Logs** (`GetUserInput`) y validación mediante **Historical Metrics** y **Contact Search**.
* **Stack:** `Amazon Connect` `Amazon Lex V2` `Amazon S3` `CloudWatch Logs` `Contact Flows` `NLU (es_419)` `CCP`

#### [Portafolio Cloud (`portfolio-nr`)](https://github.com/regueira2010/portfolio-nr) & [Jornadas Cloud 2026](https://github.com/regueira2010/jornadas-cloud-2026)
> **Arquitectura web a costo $0 (S3 + CloudFront OAC) y evolución a backend Serverless en AWS**
* **[portfolio-nr](https://d7htq4ouip6c.cloudfront.net/):** Portafolio web profesional en React 19, Vite y Tailwind CSS con arquitectura de datos desacoplada, CI/CD y despliegue optimizado en Amazon S3 + CloudFront (OAC).
* **[jornadas-cloud-2026](https://github.com/regueira2010/jornadas-cloud-2026):** Evolución desde web estática hacia un backend serverless con **AWS Lambda**, **API Gateway**, **DynamoDB** y observabilidad en **CloudWatch**.
* **Stack:** `React 19` `Tailwind CSS` `Amazon S3` `CloudFront OAC` `AWS Lambda` `API Gateway` `DynamoDB` `CloudWatch`

#### [AWS Cloud Catalog Ecosystem](https://github.com/regueira2010/AWS-API-JAVA)
> **Ecosistema Full Stack: Backend Java 21 / Spring Boot 3 + Cliente SPA React 19**
* **La idea:** Catálogo interactivo de 280 servicios de AWS, sinergias de certificación y capa gratuita, desarrollado bajo arquitectura desacoplada de alto rendimiento.
* **Backend ([AWS-API-JAVA](https://github.com/regueira2010/AWS-API-JAVA)):** Arquitectura Hexagonal, control de tráfico con Bucket4j (Rate-Limiting), caché L1 con Caffeine, validación condicional ETag (HTTP 304), Flyway migrations y Docker. Desplegado en Render con Swagger UI y OpenAPI spec.
* **Frontend ([aws-services-client](https://github.com/regueira2010/aws-services-client)):** React 19, Tailwind CSS v4, búsqueda debounced en tiempo real, persistencia en localStorage con revalidación y CI/CD con GitHub Actions.
* **Stack:** `Java 21` `Spring Boot 3` `React 19` `Tailwind CSS v4` `PostgreSQL 16` `Flyway` `Caffeine` `Docker` `OpenAPI`

#### [TaskPoints](https://github.com/regueira2010/taskpoints) & [Campus Virtual API](https://github.com/regueira2010/campus-virtual-api)
> **Productividad autónoma en navegador (React/Docker) y API educativa con TDD (Java/Spring Boot)**
* **TaskPoints:** Tablero basado en la Matriz de Eisenhower 100% autónomo en el navegador con React 19, Zustand, `BroadcastChannel` para sincronización entre pestañas y Docker/Nginx.
* **Campus Virtual API:** Servicio backend desarrollado durante el programa **Globant Talento Ready** aplicando TDD con JUnit 5, Maven, Spring Data JPA y PostgreSQL.

---

### Certificaciones, Badges & Aprendizaje Continuo

Entiendo la formación como un proceso constante que combina nube, sistemas, desarrollo y gestión:

* **Certificación AWS:** **AWS Certified Cloud Practitioner** (Amazon Web Services, 2026).
* **Especialización Amazon Connect (5 Badges `AWS Knowledge`):** *Fundamentals*, *AI Fundamentals*, *Reporting & Analytics*, *Communications Specialist* y *Developer*.
* **Cloud Foundations & Labs:** *AWS Cloud Quest: Cloud Practitioner*, *AWS SimuLearn*, 10 badges *AWS Educate* (Cloud Ops, Security, Networking, Serverless, Databases, Storage, Compute, GenAI, ML Foundations) y *Google Cloud: Infraestructura Core*.
* **Sistemas, Redes & Seguridad (Cisco):** **`Linux Essentials`**, **`Network Support and Security`** y *Learn-A-Thon 2026*.
* **Gestión & Datos:** *Google Project Management Professional Certificate* (Agile / Scrum) · *Google AI Essentials* · *Power BI* · Negociación estratégica (ESADE).
* **Inglés para TI:** *English for IT* (4 insignias Cisco) · British Council English Online 2026.
* **Desarrollo:** Formación Intensiva Java (Globant Talento Ready) · React Certified Junior (Certificates.dev) · Uso aplicado de IA / LLMs en ingeniería.

---

### 📈 Estadísticas de GitHub
![Estadísticas de Nicolás](https://github-stats-extended.vercel.app/api?username=regueira2010&show_icons=true&theme=radical&hide_border=true)

![Lenguajes más usados](https://github-stats-extended.vercel.app/api/top-langs/?username=regueira2010&layout=compact&theme=radical&hide_border=true)

---

<div align="center">
  <sub>Nicolás Regueira · Santiago, Chile · <a href="mailto:regueira2010@gmail.com">regueira2010@gmail.com</a></sub>
</div>

