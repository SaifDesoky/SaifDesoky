<p align="center">
  <a href="https://saifdesoky.github.io/"><img src="assets/hero.svg" width="100%" alt="Saif Desoky, full-stack developer and computer engineering student"></a>
</p>

<p align="center">
  <a href="https://saifdesoky.github.io/"><img alt="Portfolio" src="https://img.shields.io/badge/Portfolio-E3BD62?style=for-the-badge"></a>
  <a href="https://www.linkedin.com/in/saif-desoky"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-14110A?style=for-the-badge"></a>
  <a href="mailto:desokysaif99@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-14110A?style=for-the-badge&logo=gmail&logoColor=E3BD62"></a>
</p>

I'm a Computer Engineering student at **Modern Academy for Engineering**, graduating in 2027. I build web applications with Java, Spring Boot and React, and I also work on machine learning projects in Python.

**I'm looking for internships in software engineering, AI/ML and data.**

## Projects

<a href="https://github.com/youssefry01/najda"><img src="assets/najda.svg" width="100%" alt="NAJDA: a fire truck follows a map of Cairo to an incident while a phone shows each step of the response"></a>

### [NAJDA](https://github.com/youssefry01/najda)

A bilingual emergency response platform that connects citizens, dispatchers, responders and hospitals around one shared incident. Built by a team of nine as an academic project; it is not a live emergency service.

**My part: the web console and deployment**

- One workspace for dispatchers, hospital staff, facility managers and admins, with each role seeing only its own work
- Live updates over WebSocket, so screens refresh as incidents change
- Full English and Arabic support with a true right-to-left layout
- Backend and AI services deployed on a VPS with Docker, with automatic updates and rollback if a release fails

`Next.js` `React` `TypeScript` `TanStack Query` `Tailwind CSS` `MapLibre` `Docker`

<br>

<a href="https://saifdesoky.github.io/dispatch-lab/"><img src="assets/dispatch.svg" width="100%" alt="Dispatch Lab: three ambulances show their drive times and the nearest one drives to the call"></a>

### [Dispatch Lab](https://github.com/SaifDesoky/dispatch-lab)

When an emergency call comes in, which ambulance should go? A simulator that runs the same calls through three dispatch rules. **[Try it live](https://saifdesoky.github.io/dispatch-lab/)**

- Finds the quickest drive with Dijkstra's algorithm on a city of 510 junctions
- Event-driven engine that plays a full day in milliseconds
- In this model, going from 8 units to 10 cut the nine-in-ten response time from 15.4 to 7.9 minutes, while a more careful rule barely helped

`TypeScript` `Vite` `Vitest` `GitHub Actions`

<br>

<a href="https://github.com/SaifDesoky/printova"><img src="assets/printova.svg" width="100%" alt="Printova: a printer prints what customers, managers, delivery staff and technicians can do"></a>

### [Printova](https://github.com/SaifDesoky/printova)

A full-stack platform for selling printer spare parts and managing maintenance requests, built with a teammate.

- REST API secured with JWT access and refresh tokens
- Role-based dashboards for admins, managers, technicians and delivery staff
- Catalog, stock, suppliers, cart, orders and payments

`Java 21` `Spring Boot` `Spring Security` `PostgreSQL` `React` `Tailwind CSS` `Docker`

<br>

<a href="https://github.com/SaifDesoky/stock-hold"><img src="assets/stock.svg" width="100%" alt="Stock Hold: checking stock first and taking it later oversells, while doing both in one step sells exactly 50 items"></a>

### [Stock Hold](https://github.com/SaifDesoky/stock-hold)

A small service that stops a shop from selling the last item twice. It sets stock aside while a customer pays, and puts it back on sale if they don't.

- Checks and takes stock in one database update, so two buyers cannot get the same item
- Retrying a request returns the same hold instead of a second one
- Tested with 200 buyers at once for 50 items, on H2 and on PostgreSQL

`Java 21` `Spring Boot` `PostgreSQL` `Flyway` `JUnit` `Docker`

<br>

<a href="https://github.com/SaifDesoky/airline-price-project"><img src="assets/airline.svg" width="100%" alt="Airline prices: three planes race to each model's accuracy. Random Forest 90.7%, Decision Tree 88.8%, Logistic Regression 73.9%"></a>

### [Airline Ticket Price Classification](https://github.com/SaifDesoky/airline-price-project)

A machine learning project that sorts flights into four price categories, from cheap to very expensive.

- Cleaned and engineered features for 239,267 flight records
- Compared three models; Random Forest came out best with **90.7% accuracy** and **0.895 macro F1**
- Includes a Streamlit app for interactive predictions

`Python` `scikit-learn` `Pandas` `Streamlit`

## Skills

<img src="assets/skills.svg" width="100%" alt="Languages: Java, Python, JavaScript, TypeScript, C++, PHP. Backend: Spring Boot, Spring Security, REST APIs, Maven. Frontend: React, Next.js, Tailwind CSS, HTML, CSS. Databases: PostgreSQL, MySQL. Machine learning: scikit-learn, Pandas, NumPy, Streamlit. Tools: Git, GitHub, Docker, Postman, VS Code">
