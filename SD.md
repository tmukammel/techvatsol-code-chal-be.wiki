# System design

- [System design](#system-design)
  - [High level](#high-level)
  - [Low level](#low-level)
    - [Backend](#backend)
      - [Project architecture](#project-architecture)
      - [Folder structure](#folder-structure)
    - [Frontend](#frontend)

## High level

1. Decoupled frontend and backend.
   1. Frontend code is separate from backend code.
   2. Frontend consumes backend RESTful APIs.
   3. Both have their own server instances.
2. Simple Three tire architecture
   1. Frontend
   2. Backend
   3. Database
3. Frontend technologies
     1.  React.js
     2.  MaterialUI
     3.  Axios
4.  Backend technologies
    1.  Node.js as backend server
    2.  Express as RESTful API framework
    3.  Sequelize as database ORM
    4.  sequelize-query as RESTful `GET` APIs query translator
5.  Database
    1.  MySQL
6.  High level system design

```mermaid
graph TD
    A[Client App] <--> B[Backend server]<--> C[Database server]
```

## Low level

### Backend

#### Project architecture

```mermaid
graph TD
    A(Client request on a resource) 
    -->|HTTP| B[Node express server] 
    -->|Appropriate router| C[Express router]
    -->D[Controller]
    -->E[Service]
    -->F[Model]
```

#### Folder structure

```
.
├── app.ts
├── configs
│   └── app.config.ts
│   └── db.config.ts
│   └── index.ts
├── controllers
│   └── {Models}Controller.ts
├── db
│   ├── config
│   │   └── config.js
│   ├── migrations
│   │   └── 20221104194956-{action}-{model}.js
│   ├── models
│   │   ├── {model}.js
│   │   └── index.js
│   └── seeders
├── routes
│   ├── api
│   │   └── {models}.ts
│   ├── index.ts
│   └── urls.ts
└── services
    └── {models}.ts
```

### Frontend
