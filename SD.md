# System design

- [System design](#system-design)
  - [High level](#high-level)
  - [Low level](#low-level)
    - [Backend](#backend)
      - [Functional requirements overview](#functional-requirements-overview)
      - [Project architecture](#project-architecture)
      - [Folder structure](#folder-structure)
      - [Non-functional (Non-behvioral) requirements](#non-functional-non-behvioral-requirements)
    - [Other non-functional (non-behvioral) requirements](#other-non-functional-non-behvioral-requirements)
    - [Frontend](#frontend)
      - [Functional requirements overview](#functional-requirements-overview-1)
      - [Not mentioned functional requirements](#not-mentioned-functional-requirements)
      - [Project architecture](#project-architecture-1)
      - [Folder structure](#folder-structure-1)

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

#### Stated functional requirements

1. RESTful API web server
2. Events CRUD
   1. Events GET list has pagination function
3. Persistant RDB storage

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
│   │   └── {timestamp}-{action}-{model}.js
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

#### Assumed other possible requirements

| SL   | Status | Taks                                                         | Comment                                                      |
| ---- | ------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| 1    | ✅      | Max page size                                                | Managed by pkg sequelize-query                               |
| 2    | ❌      | Unit tests                                                   | No specific business func except CRUD, so decided not to write unit tests. |
| 3    | ❌      | Use depnedency injection to pass DB instance to service layer instead of importing | Good for reusability and reduces coupling                    |
| 4    | ✅      | Request validation                                           | Simple validation. Name should be min 5 chars. Location should be min 7 chars. Date should be in valid format. |
| 5    | ❌      | Consistant human readable error response in API              |                                                              |
| 6    | ❌      | Manage different time zones                                  |                                                              |

#### Other non-functional (non-behvioral) requirement thoughts

| SL   | Status | About           | Task                                                | Comment                                                      |
| ---- | ------ | --------------- | --------------------------------------------------- | ------------------------------------------------------------ |
| 1    | ❌      | Estimations     | Back of the envelope estimations                    | No reference data                                            |
| 2    | ❌      | Portability     | Docker                                              | Would be good                                                |
| 3    | ❌      | Security        |                                                     | Not considered                                               |
| 4    | ❌      | Maintainability |                                                     | None                                                         |
| 5    | ❌      | Reliability     |                                                     | None                                                         |
| 6    | ✅      | Scalability     | Stateless API                                       | Vertical scaling (PM2) > Horizontal scaling (multiple server) |
| 7    | ❌      | Performance     |                                                     | Performance monitoring tools                                 |
| 8    | ❌      | Reusability     | Create controller obj(s) from base controller class | API Controller classes are redundent!                        |
| 9    | ✅      | Flexibility     | Consider the basic project architecture             | Somewhat                                                     |


### Frontend

#### Stated functional requirements overview

1. User can see list of events
2. User can paginate through list of events
3. User can set number of displayed events per page
4. User can see *n* to *m* events that are being displayed of *T* total events
5. User can create new events with Name, Location, Date
6. User can edit old events

#### Assumed other possible functional requirements

| SL   | Status | Taks                                                         | Comment |
| ---- | ------ | ------------------------------------------------------------ | ------- |
| 1    | ❌      | Form validation                                              |         |
| 2    | ✅      | UI theme configuration from config file                      |         |
| 3    | ❌      | Store selected page size in browser as user preference       |         |
| 4    | ✅      | Max page size is 100                                         |         |
| 5    | ✅      | Alert of event edit/create success/fail                      |         |
| 6    | ❌      | On return to list update list                                |         |
| 7    | ❌      | Manage different time zones                                  |         |
| 8    | ❌      | Unit tests                                                   |         |
| 9    | ❌      | Atomic components for constructing larger UI components (parts) |         |

#### Project architecture

```mermaid
graph TD
    A[Components] -->|combine to form| B[Pages]
    B --> |get data from| C[Services]
    C-->|call| D[REST APIs]
    B --> |read config from| E[configs]
```

#### Folder structure

```
.
├── App.test.tsx
├── App.tsx
├── config
│   ├── env.ts
│   ├── index.ts
│   ├── pagesize.config.ts
│   ├── text.config.ts
│   └── theme.config.ts
├── http
│   ├── events.ts
│   ├── http.ts
│   ├── response.ts
│   └── urls.ts
├── index.css
├── index.tsx
├── react-app-env.d.ts
├── services
│   └── events.ts
├── setupTests.ts
├── themes
│   ├── main.theme.ts
│   └── main.theme.types.ts
└── views
    ├── components
    │   ├── background.component.tsx
    │   ├── basic-table.component.tsx
    │   ├── date-input-field.component.tsx
    │   ├── event-edit-form.component.tsx
    │   ├── header.component.tsx
    │   ├── input-field.component.tsx
    │   └── page-content.component.tsx
    └── pages
        ├── events.edit.page.tsx
        └── events.list.page.tsx
```

