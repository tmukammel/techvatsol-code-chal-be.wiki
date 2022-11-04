# Welcome to the techvatsol-code-chal-be wiki!

> **Note:** although it is not required to write such a detailed wiki to work such a small project. But as a test I would like to present how I prefer a large scale project should be understood and planned to be done by the development team.

> This wiki contains information about technovative solutions code challenge project -
> > - [Requirement understanding](#requirement-understanding)
> >
> > - Initial task breakdown
> >
> > - System design (both high level and low level)
>
> The code challenge project repositories are -
> > [System design wiki](https://github.com/tmukammel/techvatsol-code-chal-be.wiki.git)
> >
> > [Technovativesolutions code challenge backend](https://github.com/tmukammel/techsol-code-chal-be.git)
> >
> > [Technovativesolutions code challenge frontend](https://github.com/tmukammel/techsol-code-chal-fe.git)

## Requirement understanding

### Backend

- Resource based RESTful API design for a *single* data model `event`
- The event model is `name (String)`, `location (String)`, `date (Date Time)`
  - Date Time is in UTC (local time is not considered)
- Required HTTP verbs for the `event` model are
  - Retrieve a single item (GET)
  - Retrieve a list of items (GET)
  - Create an item (POST)
  - Update an item (PUT)
  - Delete an item (DELETE)
- Data is persisted in RDB
- There is only one query param requirement (for pagination) `page[number]` and `page[size]`
- The max page size is not specified, but we are going to take that as 200 (configurable).

### Frontend

- Frontend web app which communicates with the backend to manage `events` 
  - list (with pagination) using `GET /api/events?page[number]=1&page[size]=5`, (seems the page numbers start from 1)
  - create using `POST /api/events`, 
  - update using `PUT /api/events/{id}`, 
  - delete using `DELETE /api/events/{id}`
- UI and UX is loosely similar to screenshots in the coding challenge doc
  - **List of events** page (as demonstrated below)
    - Page title is **Events**
    - Page subtitle is **List of events! - **
    - Next to page subtitle ending chars **(`- `)** is **Create** event button
      - **Create** event button click takes user to **Create an event** page
    - Table header is **Show *n* entries**, which have a dropdown to specify how many `events` to show per page in the list
      - > It is specified in the req doc that user can set how many events to load per page.
      - With just a dropdown that would be *limited* nuber of choices
      - We are going to set the choices as - [5, 10, 20, 50, 100]
      - It's not stated if the user page size choice needs to be preseved in the browser, but we are going to do that for good experience.
      - It is not stated what is the maximum size of a page, but we are going to take that as 200 (configurable)
    - Each table row contatins - [see table](#list-of-events-table)
      -  `event` -
         -   `name` as **NAME**, 
         -   `location` as **LOCATION**, 
         -   `data` as **TIME** and
      - Options
        - `Edit`, `Delete`
          - as **ACTION**
          - **Edit** event button click shows **Create an event** page with edit mode
            
    - Table footer is
      - **Showing *n* to *m* of *T* results**
      - For browsing pages
        - <Previous|1|2|3|...|l|m|n|Next>
  - **Create/Edit an event** page
    - Page title is **Events**
    - Page subtitle is ***{action}* an event! - **
    - Next to page subtitle ending chars **(`- `)** is **Back** button
      - **Back** button click takes user to **List of events** page
    - Page form
      - Name field for `event.name`
      - Locaiton field as dropdown for `event.location`
      - Date field as date-picker with format `dd/mm/yyyy hh:mm` for `event.date`
    - Action button
      - Button title is ***{action}*** (Create/Update)
        - It is not stated that if `action` button should alert user about action success/fail after action is taken
          - We are going to use a simple alert to notify user of success/fail
          - After action is taken, we are going to disable action button until action response is received from server.
    - Create mode
      - Form fields are initialized as empty
      - Title is **Create an event! -**
      - Action button title is **Create**
    - Edit mode
      - Preloads `event` to edit
      - Title is **Edit an event! -**
      - Action button title is **Edit**

#### List of events table

|NAME|LOCATION|TIME|ACTION|
|:--|:--|:--|:--|
|Coding challenge|Dhaka|Nov 04, 2022 - 03:35:53 UTC|Edit Delete|
## Tasks

- [ ] Decoupled frontend and backend architecture.
- [ ] Decoupled frontend and backend project and code repos.
- [ ] Backend high level system design
- [ ] Backend low level system design
- [ ] Frontend high level system design
- [ ] Frontend low level system design
