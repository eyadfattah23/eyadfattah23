# Eyad Fattah

Backend engineer in Cairo. I build the backend systems behind Egyptian ed-tech products, including an AI service that grades 100,000 essay answers per batch.

I work spec-first: I design the data model, write the service, test it and keep it running. Most of my commits are co-authored by Claude, and I own the design, the tests and the review.

## Production systems

| System | What it does | Stack | My role | Live |
| --- | --- | --- | --- | --- |
| Essay grading service, Bassthalk | Marks students' Arabic essay answers against rubrics with OpenAI and Gemini models and returns results by webhook. A 100,000-answer batch is acknowledged about 5 seconds after upload. | TypeScript, Fastify, PostgreSQL 17 | Sole engineer | internal |
| School operations and accounting, Al Redwan | Attendance, fees, payroll, month closing and audit trail for about 2,000 students and 250 teachers a day. 1,149 automated tests. | Django, PostgreSQL, HTMX | Sole engineer, CTO | on-premises |
| Courses platform, Al Redwan | Course delivery with a real-time attendance dashboard over WebSockets. | Django REST Framework, PostgreSQL, Redis | Led the backend in a team of about ten | [wahatelredwan.com](https://wahatelredwan.com) |
| Teacher forums, Bassthalk | Teacher community with an OAuth 2.1 server and an MCP endpoint so management can query live figures from ChatGPT. | Next.js, PostgreSQL (pgvector), Redis, BullMQ | Started the project, led the backend | [montadayat-mo-salah.online](https://montadayat-mo-salah.online) |
| Silver HR system | HR system with access control scoped to city, branch or department. 254 tests. | Django REST Framework, PostgreSQL | Backend | LINK_SILVER |

LinkedIn: [in/eyad-fattah](https://www.linkedin.com/in/eyad-fattah/) · Email: eyadabdelfattah4@gmail.com
