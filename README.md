<div align="center">

<br/>

```
 ██████╗  ██████╗  ██████╗██████╗ ██╗   ██╗███████╗███████╗
██╔════╝ ██╔═══██╗██╔════╝██╔══██╗██║   ██║╚══███╔╝██╔════╝
██║  ███╗██║   ██║██║     ██████╔╝██║   ██║  ███╔╝ █████╗  
██║   ██║██║   ██║██║     ██╔══██╗██║   ██║ ███╔╝  ██╔══╝  
╚██████╔╝╚██████╔╝╚██████╗██║  ██║╚██████╔╝███████╗███████╗
 ╚═════╝  ╚═════╝  ╚═════╝╚═╝  ╚═╝ ╚═════╝ ╚══════╝╚══════╝
```

### 🚖 India's Premier Cab Booking Platform — Full-Stack Spring Boot Web App

<br/>

[![Java](https://img.shields.io/badge/Java-17-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)](https://www.oracle.com/java/)
[![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.2.5-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![Spring Security](https://img.shields.io/badge/Spring_Security-6-6DB33F?style=for-the-badge&logo=springsecurity&logoColor=white)](https://spring.io/projects/spring-security)
[![Thymeleaf](https://img.shields.io/badge/Thymeleaf-3.1-005F0F?style=for-the-badge&logo=thymeleaf&logoColor=white)](https://www.thymeleaf.org/)
[![MySQL](https://img.shields.io/badge/MySQL-8.0-4479A1?style=for-the-badge&logo=mysql&logoColor=white)](https://www.mysql.com/)
[![Maven](https://img.shields.io/badge/Maven-3.x-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)](https://maven.apache.org/)
[![Lombok](https://img.shields.io/badge/Lombok-Enabled-BC4521?style=for-the-badge)](https://projectlombok.org/)

<br/>

> **GoCruze** is a full-stack Indian cab booking web application built with **Spring Boot + Thymeleaf + Spring Security**. It serves both the **customer-facing booking experience** and a **secured admin control panel** — all in one unified application. From ride bookings across 200+ Indian cities to a live admin dashboard with image upload and credential management, GoCruze is engineered for real-world deployment.

<br/>

```
  50K+ Happy Riders  ·  200+ Cities  ·  4.9★ Rating  ·  2K+ Drivers
```

</div>

---

<br/>

## ⚡ Feature Highlights

<br/>

```
╔══════════════════════════════════════════════════════════════════════════╗
║  CUSTOMER SIDE                      ADMIN SIDE                          ║
║  ─────────────────────────────────  ──────────────────────────────────  ║
║  ✅ Ride booking form w/ validation  🔐 Secured login (Spring Security) ║
║  🚗 Fleet showcase (3 cab types)    📊 Live stat dashboard              ║
║  🛎️  Dynamic services from DB        📋 View & delete all bookings       ║
║  📬 Contact form w/ Indian phone    📞 View & delete contact messages   ║
║      validation                     🛠️  Add services with image upload   ║
║  📄 About & Cars pages              🔑 Change admin credentials         ║
║  🎨 Custom design system (Gold +    🚪 Custom logout with flash message ║
║      Dark theme, Fraunces serif)    ─────────────────────────────────── ║
╚══════════════════════════════════════════════════════════════════════════╝
```

<br/>

---

## 🏗️ Architecture Overview

<br/>

```
┌─────────────────────────────────────────────────────────────────────┐
│                        GOCRUZE APPLICATION                          │
│                                                                     │
│   ┌──────────────────┐         ┌──────────────────────────────┐     │
│   │   PUBLIC ROUTES  │         │     PROTECTED /admin/**      │     │
│   │  /, /home,       │         │  Spring Security Filter      │     │
│   │  /about, /cars,  │         │  ──────────────────────────  │     │
│   │  /services,      │         │  /admin/dashboard            │     │
│   │  /contacts       │         │  /admin/readAllBookings      │     │
│   └────────┬─────────┘         │  /admin/readAllContacts      │     │
│            │                   │  /admin/addService           │     │
│            ▼                   │  /admin/changeCredentials    │     │
│   ┌──────────────────┐         └──────────────┬───────────────┘     │
│   │   MyController   │                        │                     │
│   └────────┬─────────┘              ┌─────────▼──────────┐          │
│            │                        │  AdminController   │          │
│            ▼                        └─────────┬──────────┘          │
│   ┌──────────────────────────────────────────▼──────────────────┐   │
│   │                    SERVICE LAYER                            │   │
│   │  BookingFormService · ContactFormService ·                  │   │
│   │  ServiceFormService · AdminCredentialsService               │   │
│   └──────────────────────────┬──────────────────────────────────┘   │
│                              │                                       │
│                              ▼                                       │
│   ┌──────────────────────────────────────────────────────────────┐   │
│   │              DAO / REPOSITORY LAYER (JPA)                   │   │
│   │  BookingFormCrud · ContactFormCrud ·                        │   │
│   │  ServiceFormCrud · AdminDao                                 │   │
│   └──────────────────────────┬──────────────────────────────────┘   │
│                              │                                       │
│                              ▼                                       │
│                     ┌────────────────┐                              │
│                     │  MySQL 8.x DB  │                              │
│                     └────────────────┘                              │
└─────────────────────────────────────────────────────────────────────┘
```

<br/>

---

## 🧱 Data Models

<br/>

### 📋 BookingForm — *Customer Ride Requests*
```java
id         → Auto-generated PK
name       → @NotBlank, @Size(2–30), @Pattern(alpha only)
email      → @NotBlank, @Size(7–50)
source     → Pickup location, @Size(2–100)
destination→ Drop location,  @Size(2–100)
date       → @NotNull LocalDate
time       → @NotNull LocalTime
comfort    → Cab type (Economy / Comfort / Premium)
adult      → @Min(1) @Max(4)
children   → @Max(3)
message    → @Size(2–2000)
```
> **Business Rule:** Total passengers (adult + children) cannot exceed 4 — enforced in controller logic.

<br/>

### 📬 ContactForm — *Customer Enquiries*
```java
id      → Auto-generated PK
name    → @NotEmpty, @Size(2–30)
email   → @NotEmpty, @Size(5–50)
phone   → @Pattern("^[6-9]\\d{9}$")  ← Indian mobile number validation
message → @NotEmpty, @Size(3–500)
```

<br/>

### 🛎️ ServiceForm — *Admin-Managed Services*
```java
id          → Auto-generated PK
title       → Service name
description → @Lob TEXT — rich description
image       → Filename of uploaded image (served from /static/myserviceimg/)
```

<br/>

### 🔐 Admin — *Secured Admin Account*
```java
sn       → Auto-generated PK
username → @Column(unique=true, length=50)
password → BCrypt-encoded via DelegatingPasswordEncoder
```

<br/>

---

## 🔒 Security Architecture

GoCruze uses **Spring Security 6** with a fully custom configuration:

```
┌─────────────────────────────────────────────────────────┐
│               SecurityConfig (Bean)                     │
│                                                         │
│  Public:   /** → permitAll()                            │
│  Protected: /admin/** → authenticated()                 │
│                                                         │
│  Login:    /login  → success → /admin/dashboard         │
│  Logout:   /dologout → CustomLogoutHandler              │
│             → sets ServletContext "logout" flag         │
│             → invalidates session                       │
│             → deletes JSESSIONID cookie                 │
│             → redirects to /login                       │
│                                                         │
│  Password: DelegatingPasswordEncoder (BCrypt default)   │
│  UserDetails: UserDetailsServiceImpl (loads from DB)    │
└─────────────────────────────────────────────────────────┘
```

Credential updates are handled securely:
1. Old credentials verified against BCrypt hash
2. New password encoded before saving
3. Custom `@Modifying` JPQL query updates the admin row atomically

<br/>

---

## 📁 Project Structure

```
GoCruze/
├── src/main/java/tech/codehunt/
│   ├── TaxiBookingApplication.java          ← Entry point
│   │
│   ├── config/
│   │   ├── SecurityConfig.java              ← Spring Security 6 filter chain
│   │   ├── UserDetailsServiceImpl.java      ← Loads admin from DB
│   │   └── CustomLogoutHandler.java         ← Sets logout flash via ServletContext
│   │
│   ├── controller/
│   │   ├── MyController.java                ← Public pages + form submissions
│   │   └── AdminController.java             ← All /admin/** routes
│   │
│   ├── model/
│   │   ├── BookingForm.java                 ← Ride booking entity
│   │   ├── ContactForm.java                 ← Customer enquiry entity
│   │   ├── ServiceForm.java                 ← Dynamic service card entity
│   │   └── Admin.java                       ← Admin credentials entity
│   │
│   ├── dao/
│   │   ├── BookingFormCrud.java             ← JpaRepository<BookingForm, Integer>
│   │   ├── ContactFormCrud.java             ← JpaRepository<ContactForm, Integer>
│   │   ├── ServiceFormCrud.java             ← JpaRepository<ServiceForm, Integer>
│   │   └── AdminDao.java                    ← Custom @Query for credential update
│   │
│   └── service/
│       ├── BookingFormService.java          ← Interface
│       ├── BookingFormServiceImpl.java      ← Implementation
│       ├── ContactFormService.java
│       ├── ContactFormServiceImpl.java
│       ├── ServiceFormService.java
│       ├── ServiceFormServiceImpl.java      ← File upload logic (@Transactional)
│       ├── AdminCredentialsService.java
│       └── AdminCredentialsServiceImpl.java ← BCrypt verify + update
│
├── src/main/resources/
│   ├── application.properties
│   ├── static/
│   │   └── myserviceimg/                   ← Uploaded service images land here
│   └── templates/
│       ├── index.html                      ← Homepage + Booking form
│       ├── about.html
│       ├── cars.html                       ← Fleet showcase
│       ├── services.html                   ← Dynamic (DB-driven)
│       ├── contacts.html                   ← Contact form
│       ├── adminlogin.html                 ← Custom login page
│       ├── fragments/
│       │   ├── layout.html                 ← Shared head, nav, footer fragments
│       │   └── admin.html                  ← Admin sidebar + CSS fragments
│       └── admin/
│           ├── dashboard.html              ← Stat cards + quick actions
│           ├── readallbookings.html        ← Bookings table + delete
│           ├── readallcontacts.html        ← Contacts table + delete
│           ├── addservice.html             ← Image upload form
│           └── changecredentials.html      ← Credential update form
│
└── pom.xml
```

<br/>

---

## 🎨 Design System

GoCruze ships with a **custom CSS design system** embedded in `fragments/layout.html`:

```css
:root {
  --ink:        #0c0c10;   /* Near-black text */
  --gold:       #c9921c;   /* Brand gold — primary accent */
  --gold2:      #e0aa30;   /* Lighter gold for gradients */
  --gold-faint: rgba(201,146,28,.09);
  --dark:       #14141a;   /* Fleet section dark bg */
  --white:      #faf9f6;   /* Warm off-white body */
  --cream:      #f2ede5;   /* Section backgrounds */
  --muted:      #6a6a76;   /* Secondary text */
}

Typography:
  Display  → Fraunces (variable-weight serif, italic for hero emphasis)
  Body     → Plus Jakarta Sans (8 weights, 300–900)
```

**UI Components built from scratch:** Hero section, booking card with ride tabs, fleet cards, why-us grid, 4-step how-it-works, CTA strip, flash messages, admin stat cards, admin sidebar.

<br/>

---

## 🔧 Tech Stack

| Layer | Technology |
|---|---|
| **Language** | Java 17 |
| **Framework** | Spring Boot 3.2.5 |
| **Web Layer** | Spring Web MVC |
| **Templating** | Thymeleaf 3.1 + `thymeleaf-extras-springsecurity6` |
| **Security** | Spring Security 6 (BCrypt, custom UserDetailsService) |
| **Persistence** | Spring Data JPA + Hibernate |
| **Database** | MySQL 8.x |
| **Validation** | Jakarta Bean Validation (`@Valid`, `@Pattern`, `@Size`, etc.) |
| **Boilerplate** | Lombok (`@Getter`, `@Setter`, `@ToString`, `@NoArgsConstructor`) |
| **File Upload** | Spring Multipart (`max 10MB`, configurable upload dir) |
| **Build** | Maven (mvnw wrapper included) |
| **Server Port** | `8082` |

<br/>

---

## 🚀 Getting Started

### Prerequisites

- ☕ Java 17+
- 🐬 MySQL 8.x running locally
- 📦 Maven (or use the included `./mvnw` wrapper)

<br/>

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/GoCruze.git
cd GoCruze
```

<br/>

### 2. Create the Database

```sql
CREATE DATABASE taxibookingdb;
```

Then insert the default admin account (password will be BCrypt-encoded on first credential change):

```sql
USE taxibookingdb;
INSERT INTO admin (username, password)
VALUES ('admin', '{bcrypt}$2a$10$...');   -- use a BCrypt hash of your chosen password
```

> **Tip:** You can generate a BCrypt hash at [bcrypt-generator.com](https://bcrypt-generator.com) or use Spring's `PasswordEncoderFactories`.

<br/>

### 3. Configure `application.properties`

```properties
# Database
spring.datasource.url=jdbc:mysql://localhost:3306/taxibookingdb
spring.datasource.username=your_db_username
spring.datasource.password=your_db_password

# Upload directory (images land here)
app.upload.dir=${user.dir}/src/main/resources/static/myserviceimg/

# Server
server.port=8082
```

<br/>

### 4. Run the Application

```bash
./mvnw spring-boot:run
```

| Destination | URL |
|---|---|
| 🏠 Homepage | `http://localhost:8082/` |
| 🔐 Admin Login | `http://localhost:8082/login` |
| 📊 Admin Dashboard | `http://localhost:8082/admin/dashboard` *(requires login)* |

<br/>

---

## 🌐 Route Reference

### Public Routes (`MyController`)

| Method | URL | View | Description |
|--------|-----|------|-------------|
| `GET` | `/` `/home` `/index` | `index.html` | Homepage with hero + booking form |
| `GET` | `/about` | `about.html` | About GoCruze |
| `GET` | `/cars` | `cars.html` | Fleet showcase |
| `GET` | `/services` | `services.html` | Dynamic services (from DB) |
| `GET` | `/contacts` | `contacts.html` | Contact page + form |
| `GET` | `/login` | `adminlogin.html` | Admin login |
| `POST` | `/bookingform` | redirect → `/` | Submit ride booking |
| `POST` | `/contactform` | redirect → `/contacts` | Submit contact enquiry |

### Admin Routes (`AdminController`) — 🔐 Authenticated only

| Method | URL | View | Description |
|--------|-----|------|-------------|
| `GET` | `/admin/dashboard` | `admin/dashboard.html` | Stats: total bookings, contacts, services |
| `GET` | `/admin/readAllBookings` | `admin/readallbookings.html` | All ride bookings table |
| `GET` | `/admin/deleteBooking/{id}` | redirect | Delete a booking |
| `GET` | `/admin/readAllContacts` | `admin/readallcontacts.html` | All contact messages |
| `GET` | `/admin/deleteContact/{id}` | redirect | Delete a contact |
| `GET` | `/admin/addService` | `admin/addservice.html` | Add service form |
| `POST` | `/admin/addService` | redirect | Save service + upload image |
| `GET` | `/admin/changeCredentials` | `admin/changecredentials.html` | Change credentials page |
| `POST` | `/admin/changeCredentials` | redirect → dashboard | Update username + BCrypt password |
| `GET` | `/dologout` | redirect → `/login` | Custom logout with session cleanup |

<br/>

---

## 🛡️ Validation Rules

| Field | Rule |
|---|---|
| **Rider Name** | Alphabets only, 2–30 chars (`^[A-Za-z ]+$`) |
| **Pickup / Drop** | 2–100 chars, not blank |
| **Email** | Valid length 7–50 |
| **Cab Type** | Must select one (Economy / Comfort / Premium) |
| **Adults** | Min 1, Max 4 |
| **Children** | Max 3 |
| **Total Passengers** | Must not exceed 4 (controller-level check) |
| **Contact Phone** | Valid Indian mobile: `^[6-9]\d{9}$` |
| **Contact Message** | 3–500 chars |
| **Booking Message** | 2–2000 chars |

All validation errors are shown **inline** on the same page (no redirect) via `BindingResult` + Thymeleaf error rendering.

<br/>

---

## 📸 Image Upload Flow

```
Admin fills "Add Service" form
       │
       ▼
MultipartFile arrives at POST /admin/addService
       │
       ├─ @InitBinder blocks direct binding of 'image' field
       │   (prevents raw string injection)
       │
       ▼
ServiceFormServiceImpl.addService()
       │
       ├─ @Transactional(rollbackOn = Exception.class)
       │   → If DB save fails, file is NOT written
       │   → If file write fails, DB row is rolled back
       │
       ├─ Saves ServiceForm to DB (gets ID)
       │
       ├─ Resolves upload path from ${app.upload.dir}
       │   (injected via @Value — no hardcoded paths!)
       │
       ├─ Creates directory if it doesn't exist
       │
       └─ Files.copy(inputStream, filePath, REPLACE_EXISTING)
              → File lands in /static/myserviceimg/
              → Served directly by Spring as a static resource
```

<br/>

---

## 💡 Engineering Decisions Worth Noting

| Decision | Why It Matters |
|---|---|
| **`@Value("${app.upload.dir}")`** | Upload path is configurable via properties — no hardcoded OS paths, deploys cleanly on any machine |
| **`@InitBinder` to block `image` field** | Prevents binding a raw String to the `image` field; multipart file is handled separately and safely |
| **`@Transactional(rollbackOn = Exception.class)`** | DB row and file write are atomic — no orphan DB records if image save fails |
| **`DelegatingPasswordEncoder`** | Future-proof password encoding — can migrate hash algorithms without breaking existing passwords |
| **`CustomLogoutHandler`** | Uses `ServletContext` attribute to pass a logout success flag to the login page without a query param |
| **Service Interface + Impl pattern** | Every service is behind an interface — clean separation of contract from implementation |
| **Thymeleaf Fragments** | `layout.html` and `admin.html` house shared head/nav/sidebar — zero HTML duplication across 10 templates |
| **`RedirectAttributes` + Flash messages** | Post-Redirect-Get pattern for all form submissions — no duplicate-submission on browser refresh |
| **Indian phone validation via `@Pattern`** | Uses String field with regex (`^[6-9]\d{9}$`) instead of `Long` — avoids annotation overflow on large numbers |

<br/>

---

## 🗄️ Database Schema

```sql
-- Auto-created by Hibernate (ddl-auto=update)

CREATE TABLE admin (
    sn       INT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(50) UNIQUE,
    password VARCHAR(255)
);

CREATE TABLE bookingform (
    id          INT AUTO_INCREMENT PRIMARY KEY,
    name        VARCHAR(30)   NOT NULL,
    email       VARCHAR(50)   NOT NULL,
    source      VARCHAR(100)  NOT NULL,
    destination VARCHAR(100)  NOT NULL,
    time        TIME          NOT NULL,
    date        DATE          NOT NULL,
    comfort     VARCHAR(20)   NOT NULL,
    adult       INT           NOT NULL,
    children    INT           NOT NULL,
    message     VARCHAR(2000) NOT NULL
);

CREATE TABLE contactform (
    id      INT AUTO_INCREMENT PRIMARY KEY,
    name    VARCHAR(30)  NOT NULL,
    email   VARCHAR(50)  NOT NULL,
    phone   VARCHAR(15)  NOT NULL,
    message VARCHAR(500) NOT NULL
);

CREATE TABLE service (
    id          INT AUTO_INCREMENT PRIMARY KEY,
    image       VARCHAR(255),
    title       VARCHAR(100),
    description TEXT
);
```

<br/>

---

## 👨‍💻 Author

<div align="center">

**Divyansh**
`tech.codehunt` — Full-Stack Java Developer

*Spring Boot · Spring Security · Thymeleaf · MySQL*

</div>

---

<div align="center">

```
Built with ☕ Java  ·  🌱 Spring Boot  ·  🔐 Spring Security  ·  🍃 Thymeleaf
```

⭐ **Star this repo** if GoCruze impressed you!

</div>
