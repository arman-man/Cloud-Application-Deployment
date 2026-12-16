# Cloud-Application-Deployment

## Overview

Deployed a Node.js REST API on Google Cloud Platform, configured Google Datastore, and implemented user access using Auth0, OAuth 2.0, and OpenID Connect.

## Technology Stack

| Component | Technology |
| --- | --- |
| Runtime | Node.js |
| Language | JavaScript |
| API framework | Express.js |
| Cloud platform | Google Cloud Platform (App Engine) |
| Database | Google Cloud Datastore |
| Authentication | Auth0, OAuth 2.0, OpenID Connect |
| Token validation | JSON Web Tokens (JWT), JWKS |
| Web interface | Handlebars, HTML, CSS |
| HTTP requests | Axios |
| API testing | Postman |

## Technical Features

- REST API endpoints for boat and load management, including create, read, update, and delete operations.
- Cloud-based persistence of user, boat, and load entities using Google Cloud Datastore.
- Auth0 integration for user authentication, login, logout, and profile access.
- JWT validation middleware and ownership-based authorization for restricted boat operations.
- Management of relationships between users, boats, and cargo loads.
- Cursor-based pagination for boat and load collections.
- Request validation, JSON responses, and HTTP status code handling.
- Server-rendered home and profile pages using Handlebars.
- API documentation and Postman tests covering successful requests and error responses.
- Google App Engine deployment configuration.

## Architecture

The application uses an Express.js server with separate API routers for authentication, users, boats, and loads. Datastore model functions handle entity persistence, while shared middleware provides JWT validation and HTTP request handling. Auth0 supports user authentication through OAuth 2.0 and OpenID Connect. Boat ownership checks restrict selected operations, and relationship helpers manage associations between users, boats, and loads. Handlebars templates provide the browser-based home and profile pages. The application includes a Google App Engine configuration for cloud deployment.

## Installation & Running Locally

Set `APP_URL` in `src/API/utility/constants.js` to `http://localhost:8080`. A configured Auth0 application and Google Cloud Datastore credentials are required for authentication and database access.

Install dependencies from the repository root:

```bash
npm install
```

The original project specifies the following startup command:

```bash
npm start
```

The server is configured to use port 8080 by default. The current source layout requires the startup script, router import paths, helper import paths, and Handlebars views directory to be aligned before local execution.

## API Documentation & Testing

- [API Documentation](docs/API_Documentation.pdf)
- [Postman Collection](postman/project.postman_collection.json)
- [Postman Environment](postman/project.postman_environment.json)

## Screenshots

### Home
<img width="800" alt="Home Page" src="https://github.com/arman-man/Harbor-Logistics-Platform/assets/84875686/9da27730-8024-44b6-a170-761b85b5af10">

### Profile
<img width="800" alt="Profile Page" src="https://github.com/arman-man/Harbor-Logistics-Platform/assets/84875686/7e094c61-5b04-4e34-8819-e2851725dbc3">
