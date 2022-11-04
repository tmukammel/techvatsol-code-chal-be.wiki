# System design

- [System design](#system-design)
  - [High level](#high-level)
  - [Low level](#low-level)
    - [Backend](#backend)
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
        4.  sequelize-query as RESTful `GET` APIs query translation
5.  Database
    1.  MySQL
6.  High level system design

```mermaid
graph TD
    A[Client App] <--> B[Backend server]<--> C[Database server]
```

## Low level

### Backend

### Frontend
