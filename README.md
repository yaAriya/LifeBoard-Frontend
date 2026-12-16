# LifeBoard

LifeBoard is a small app for tasks, goals and a daily schedule.
It has **two parts in two GitHub repos**:

- **Frontend** — this repo. Static HTML + CSS pages.
- **Backend** — [LifeBoard-Backend](https://github.com/yaAriya/LifeBoard-Backend). Java app with MySQL.

The frontend is **not connected** to the backend yet. Pages show hard-coded data.

## Frontend pages

| File | What it shows |
| --- | --- |
| `index.html` | Dashboard with counts and recent tasks |
| `goalCards.html` | Goal cards and progress |
| `schedule.html` | Weekly schedule |
| `todoList.html` | Task list with checkboxes |
| `profilePage.html` | User profile |
| `settings.html` | Settings |
| `loginPage.html` | Log in |
| `createAccPage.html` | Create account |

## Patterns

**Frontend**
- One page = one HTML file + one CSS file. No shared style file.
- Same layout on every page: header → search → main → footer.
- Bootstrap grid (`row`, `col-*`) for columns, custom classes for the look.
- Mobile first. Base CSS is for small screens. At `768px` a media query changes the header, hides the footer and shows the desktop menu.

**Backend**
- Flow is `controller → service → DAO → entity`. Services use `@Transactional`.
- Errors go through custom exceptions: `NotFoundException`, `InvalidEntityException`, `CardServiceException`, `UserServiceException`.
- Controllers turn them into HTTP answers: **400** bad data, **404** not found, **503** DB down, **500** other errors.

## Technologies (8)

1. **HTML5 + CSS3** — page structure, flexbox, media queries.
2. **Bootstrap 5.3 CSS / 5.0.1 JS** — grid and components, from jsDelivr CDN.
3. **Google Fonts + SVG icons** — Lato, League Spartan, `bi bi-*` inline icons.
4. **Java 25 + Maven** — backend code and build.
5. **Spring MVC 7** — controllers and config. No Spring Boot.
6. **Hibernate 7 + HikariCP** — work with the database.
7. **MySQL** — database `lifeBoard` at `127.0.0.1:3306`.
8. **Servlet container (Tomcat)** — runs the backend. There is no embedded server.

## How to run

**Frontend only**

Double-click `index.html`. Or, in this folder:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000`. You need internet for Bootstrap and fonts.

**With the backend**

1. Start MySQL and create the `lifeBoard` database.
2. In the backend repo, check `src/main/resources/database.properties`. Change the user and password if needed.
3. Build the backend: `mvn package`.
4. Put the WAR file into Tomcat (Servlet 6.1+) and start Tomcat.
5. Open the frontend pages. They still do not call the backend API.

## Things to remember

- Frontend CSS is **5.3**, but the JS bundle is **5.0.1**. Use one version.
- The bell link `./notificationPage` has no file. The search field is `readonly`. Two checkboxes in `todoList.html` use `id="task1"`.
- `.form-control` uses `!important` to override Bootstrap padding.
- The backend needs Tomcat. `mvn package` alone does not start it. JSP views are not in the repo yet.
- `database.properties` has a plain password. Do not commit real secrets to GitHub.
