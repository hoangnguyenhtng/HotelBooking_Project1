# Hotel Booking — Full-stack Application

Academic online hotel booking application with a React frontend and Spring Boot backend.

**Repository:** `hotel-booking-fullstack`  
**Technology:** Java 17, Spring Boot 3.3.3, MySQL/JPA, React, react-scripts, Cypress  
**Visibility:** Public  

Course project. Related hotel-booking-spring-boot contains a separate backend snapshot; compare changes before considering consolidation.

[Original detailed guide](README.vi.md)

## Key features

- Room search, room details and booking workflows are documented.
- Separate frontend and backend implementations.

## Project workflow

React client → Spring Boot web API → JPA/MySQL storage → room/booking workflows.

## Repository structure

| Path | Purpose |
| --- | --- |
| [`HotelBooking/HotelBooking/`](HotelBooking/HotelBooking/) | Backend project |
| [`HotelBooking/HotelBooking_FrontEnd/`](HotelBooking/HotelBooking_FrontEnd/) | Frontend project |

## Getting started

Use the GitHub **Code** menu to copy the current clone URL, clone the repository, and open its root folder. Follow the environment and project-specific instructions below.

From the repository root, use an isolated development environment and the commands appropriate for your platform.

```bash
# Consult the existing guide and each nested project's manifests.
cd HotelBooking
```

Configure a local development database and verify the backend and frontend ports. Preserve historical coursework, and avoid committing actual booking/customer details.

### Backend

Configure a local test MySQL database and test-only services before startup. JDK 17 is required by the backend POM.

```bash
cd HotelBooking/HotelBooking
./mvnw validate
./mvnw spring-boot:run
```

Use `mvnw.cmd` on Windows. In a separate terminal from the repository root:

```bash
cd HotelBooking/HotelBooking_FrontEnd
npm ci
npm start
```

Review the API origin/port in the client. Frontend `npm run build` and Cypress scripts are declared in the manifest; lockfile and dependency compatibility remain to be checked.

## Verification checklist

Run backend tests against an isolated database, then launch both apps and verify room browsing and mock booking. Cypress is configured; run only against a suitable local instance.

These are recommended verification steps, not a claim that this README update executed builds, tests or device integration. Record the environment, inputs and observed results before relying on the project.

## License and attribution

No root-level license file was found during this review. Do not assume permission to redistribute; retain original credits and check licenses in nested projects, external libraries and assets.
