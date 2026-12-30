# Islam Omar — Portfolio

Personal portfolio of **Islam Omar**, a Back-End Developer specialized in the **.NET** ecosystem (C#, ASP.NET Core, Entity Framework Core, SQL Server).

**Live site:** [islam3mar.github.io/portfolio](https://islam3mar.github.io/portfolio/)

---

## About

I'm a Back-End Developer with 2 years of freelance experience and a back-end internship. I build secure, production-ready RESTful APIs and MVC systems with ASP.NET Core, Clean/Onion Architecture, and EF Core, solving real business problems such as billing and payments, HR and payroll, and role-based access. I focus on secure authentication and authorization (JWT, ASP.NET Core Identity) and clean, maintainable code (SOLID, design patterns).

I'm open to Back-End Developer roles in the .NET ecosystem, remote or on-site.

## Experience

### Back-End Developer Intern (.NET MVC), Pioneers Solutions (Sep 2026 – Oct 2026)

- Built the back-end of an HR system and a billing system (ASP.NET Core MVC) from a written SRS, owning features end to end under code review.
- Protected payroll and employee data: prevented data loss when employees are removed and secured sensitive data, keeping records for audits.
- Addressed late payments and credit risk by enforcing client credit limits and automating due-date and overdue reminders.
- Made online payments reliable by handling payment confirmations safely so a client is never charged twice.

### Freelance Full-Stack Developer (Frontend & Backend), Remote (Oct 2024 – Oct 2026)

- Worked on front-end and back-end tasks for clients using ASP.NET Core and JavaScript.
- Built e-commerce stores for clients who needed to sell online, along with landing pages and portfolio websites.
- Debugged client applications, tracked down the root cause of bugs, and delivered fixes.

## Featured projects

| Project | Highlights | Links |
|---|---|---|
| **Bills System** | End-to-end billing covering clients, invoices, credit control and online payments; per-client credit limits that block over-limit bills and warn at 90%; Stripe Checkout with signature-verified webhooks, refunds and disputes; Arabic/English PDF invoices (QuestPDF); MailKit reminders with catch-up after downtime | [Live](https://bills.runasp.net/) · [Code](https://github.com/Islam3mar/BillsSystem) |
| **HRMS** | Arabic (RTL) HR system for employees, attendance and payroll using Clean Architecture; cookie authentication with BCrypt; AES encryption; page-level authorization (View/Add/Edit/Delete) via a custom filter; Excel import/export (ClosedXML) and month locking; dynamic payroll with immutable approved-payslip snapshots | [Live](https://hrmsapp.runasp.net/) · [Code](https://github.com/Islam3mar/HRMS) |
| **Kon Sanad** (graduation project, A+) | Role-based charity management API (5 roles) with Clean Architecture and JWT; donations, warehouse management and KPI dashboard; SignalR and Redis real-time notifications; background job for campaign end-date alerts; PDF reports | [Live](https://kon-sanad-whbi.vercel.app/login) · [Code](https://github.com/ahmed-samir10/GraduationProject) |
| **E-Commerce RESTful API** | Onion Architecture, JWT, Redis caching, Stripe, Specification pattern, Swagger docs | [Live API](https://splendid-commitment-production-3ff6.up.railway.app/swagger) · [Code](https://github.com/Islam3mar/ECommerceAPI) |
| **Gym Management System** | ASP.NET MVC, 3-tier architecture, Identity roles (Admin / Trainer / Member), session booking | [Live](https://gym-system-0.runasp.net/) · [Code](https://github.com/Islam3mar/GymSystemMVC) |

Demo logins are available on request.

## Tech stack

- **Back-End:** C# (.NET), .NET Core, ASP.NET Core MVC, ASP.NET Web API, Entity Framework Core (Fluent API), LINQ, T-SQL, SQL Server, Redis, SignalR
- **Libraries & Integrations:** AutoMapper, FluentValidation, Stripe, QuestPDF, ClosedXML, MailKit, BCrypt
- **Concepts:** OOP, SOLID, Clean/Onion Architecture, Repository, Unit of Work, Specification, RESTful APIs, Dependency Injection
- **Security:** Authentication & Authorization, JWT, ASP.NET Core Identity, AES encryption
- **Front-End:** HTML5, CSS3, JavaScript (ES6), Bootstrap, jQuery, responsive web design
- **Testing:** API testing (Postman, Swagger), manual testing
- **Tools:** Visual Studio, Git, GitHub, Postman, Swagger, SSMS, Azure DevOps
- **Currently learning:** React, Unit Testing with xUnit

## Education

**B.Sc., Physics & Computer Science** — Faculty of Science, Menofia University (Class 2021–2026, GPA: Very Good, 84%)

Bachelor thesis: Kon Sanad Charity Management System (Grade: A+).

## Training

- **Back-End Development Diploma (.NET Track)**, Route Academy (Dec 2025 – Jul 2026): C#, OOP, LINQ, SQL Server, EF Core, MVC and Web APIs, SOLID, and Agile with Azure DevOps.
- **Additional:** Web Development and Intro to Programming/OOP (CaptainDev), AWS Academy Cloud Foundations, and Data Structures & Algorithms.

## Languages

Arabic (native), English (professional working proficiency, B2)

## About this repository

This repo hosts the portfolio site itself, a single static page deployed with **GitHub Pages**.

```
portfolio/
├── index.html          # the portfolio (HTML, CSS and JS in one file, no build step)
├── Islam_Omar_CV.pdf   # CV (PDF)
└── Islam_Omar_CV.docx  # CV (Word)
```

To run it locally, open `index.html` in a browser.

## Contact

- Email: [islam3marahmed@gmail.com](mailto:islam3marahmed@gmail.com)
- LinkedIn: [linkedin.com/in/islam-omar-3ba867266](https://linkedin.com/in/islam-omar-3ba867266)
- GitHub: [github.com/Islam3mar](https://github.com/Islam3mar)
- Location: Egypt
