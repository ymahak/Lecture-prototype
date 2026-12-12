# Online Lecture Marketplace Prototype (CA · CS · CMA · CFA)

A clickable concept prototype of an online lecture marketplace for professional-course students, prepared for the FacultyDekho brief. Students browse courses by exam and level, compare faculty, buy through a simulated Razorpay checkout and track their orders. Admins manage faculty, courses and orders.

**Live demo:** https://ymahak.github.io/Lecture-prototype/
**Project proposal:** https://ymahak.github.io/Lecture-prototype/proposal.html

| Account | Email | Password |
|---|---|---|
| Student | `student@demo.in` | `demo123` |
| Admin | `admin@demo.in` | `admin123` |

![Home](screenshots/home.png)

## Features

**Catalog**
- Exam categories (CA, CS, CMA, CFA) with their levels (Foundation, Inter, Final, Executive, Professional, CFA Levels 1–3)
- Course listings with faculty, hours, lecture count, language, price, MRP and discount
- Search across courses, subjects and faculty; filters for exam, level, language and maximum price; sorting by popularity or price
- Course detail pages and faculty profile pages listing every course by that teacher

**Student portal**
- Registration and login (demo)
- Cart and "Buy now"
- Razorpay checkout flow (simulated in test mode: no real payment and no card details collected) with a payment-confirmation screen
- Dashboard with purchased courses and order history, including payment IDs

**Admin dashboard**
- Overview: revenue, orders, students, published courses, revenue by exam, latest orders
- Manage courses: add, edit, publish or hide
- Manage faculty: add and edit profiles
- All orders

Video hosting, streaming, live classes and LMS features are out of scope, as the brief specified.

| Course page | Checkout | Admin | Mobile |
|---|---|---|---|
| ![Course](screenshots/course.png) | ![Checkout](screenshots/checkout.png) | ![Admin](screenshots/admin.png) | ![Mobile](screenshots/mobile.png) |

## Tech

The prototype is a single, dependency-free `index.html` (HTML, CSS and vanilla JavaScript) with sample data stored in `localStorage`.

The production build is planned as:

| Layer | Plan |
|---|---|
| Frontend | React.js, mobile-responsive |
| API | Node.js + Express REST API |
| Database | MongoDB (Users, Faculty, Courses, Orders) |
| Payments | Razorpay Orders API + Checkout, with server-side signature verification and webhooks |
| Auth | bcrypt + JWT, separate student and admin roles |
| Deployment | Vercel + Render + MongoDB Atlas, with full source code handover |

## Run locally

Open `index.html` in any browser. No build step is needed.

## Author

**Mahak Yadav**, full-stack MERN and React Native developer
[GitHub](https://github.com/ymahak) · [LinkedIn](https://linkedin.com/in/mahak-yadav-y)

Built with an AI-assisted workflow (Claude, Cursor). All faculty, courses, students and prices are fictional sample data. The product idea and the FacultyDekho name belong to the client.
