# Hi, I'm Khaled 👋

Senior full-stack engineer in Cairo, Egypt. For four years I built [Sakneen](https://www.sakneen.com) (Y Combinator W21), the multi-tenant sales platform Egypt's leading real-estate developers use to run property launches. I joined as a software engineer in 2022 and was promoted twice, reaching senior in 2025.

I work across the whole product: React and Next.js on the web, React Native and Expo on mobile, Node.js, NestJS, MongoDB and PostgreSQL on the backend, and Google Cloud and BigQuery for data.

### Some of what I've shipped

- **Taskeen, the launch allocation engine**: owned it from API to dashboard. A main selling point in winning contracts with large new regional developers in Egypt: it shortens launches, settles unit conflicts between sales teams and admins, and distributes units to buyers fairly. It matches buyers' Expressions of Interest to units through priority rounds and maximum matching (Kuhn's algorithm), uses a revision fence inside MongoDB transactions so no unit ever goes to two buyers, and keeps Salesforce in sync through a transactional outbox. About 600 tests.
- **Unit holds for sales reps**: lock-free holds where one atomic update and a short lease give exactly one winner when two reps grab the same unit. About 200 tests.
- **Dynamic form engine**: lets each developer's admins build their own EOI, reservation and other forms. Versioned, with 18 field types, conditional fields and ID / passport OCR, plus a no-code builder with a 19-check publish validator.
- **SakneenPro mobile app**: built in about six weeks, largely single-handed. One Expo / React Native codebase for iOS, Android and web.
- **SODIC e-commerce storefront**: an Arabic / English storefront on Next.js 16. I cut its load time (LCP) from 13.5 s to 0.2 s and it scores 99 on Lighthouse.
- **Design-system migration**: led the sales app's move from Ant Design to shadcn/ui and Tailwind across about 1,000 files, after co-leading its Next.js 12 to 15 upgrade, without pausing feature work.
- **Payment plans, offers and maps**: dynamic payment plans and customized offer PDFs, one of Sakneen's selling points, served by a server-side PDF service with worker threads and a content-addressed cache; plus all Mapbox GL maps in the sales app and dashboard.
- **Auth0 to Stytch**: moved new organizations to Stytch to cut authentication costs for multi-tenant customers, behind a setting with rollback.
- **Learning website student dashboard** (freelance, 2024): designed the PostgreSQL database and built the API and the dashboard with NestJS, TypeORM, GraphQL and Apollo Client. Used in production to follow and update students' progress and grades.

Most of that code is private company or client work. The public repositories here are earlier learning projects from 2021–2022.

### Stack

TypeScript · React · Next.js · React Native · Expo · Node.js · NestJS · MongoDB · PostgreSQL · Redis · Tailwind CSS · Mapbox GL · Google Cloud · BigQuery · Salesforce · Jest · Vitest · Cypress

I wrote the AI-agent guidance (AGENTS.md, CLAUDE.md, Cursor rules, a code-review skill) for four repositories and work with Claude Code and Cursor daily.

### Contact

I'm open to senior full-stack, frontend, backend and React Native roles, remote or on-site, in Egypt, the Gulf or Europe.

[LinkedIn](https://www.linkedin.com/in/khaledelkhoreby) · elkhorebykhaled@gmail.com
