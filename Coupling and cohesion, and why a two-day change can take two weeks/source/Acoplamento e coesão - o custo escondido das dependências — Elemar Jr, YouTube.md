# Acoplamento e coesão: o custo escondido das dependências

Source: https://www.youtube.com/watch?v=H5uaRt1n8ew
Channel: ElemarJR TV (@elemarjr), https://www.youtube.com/channel/UCu9z8POFIpnxBcZ3Hj5rZQg
Author: Elemar Jr (the channel is his; he presents the video)
Published: 2 December 2026
Length: 28:01
Language: Portuguese
Views and likes when read (14 December 2026): 603 views, 49 likes
Transcript: YouTube auto-generated Portuguese captions, read through the TubeAlfred YouTube connector on 14 December 2026 (786 caption lines). The summary below follows the video chapters and was checked line by line against the captions.

## Chapters (from the video description)

00:00 The coupon and the rule. 03:25 The five types of coupling. 07:13 How a change spreads. 10:47 Patterns and trade-offs. 15:45 Cohesion. 19:40 Boundaries and modularity. 22:17 Conway's law and teams. 24:46 Volatility and conclusion.

## Summary

### The coupon (0:00)
- A course platform wants discount coupons. The developer estimates "dois ou três dias" and it takes "duas ou três semanas" (the video description says "dois dias" and "duas semanas"). The rule was simple, but he had to touch "quatro ou cinco lugares", and only two were directly related to the coupon. The developer was not incompetent and the code was not ugly.
- Everyone learns "low coupling, high cohesion", few can say what it means, and fewer can relate it to cost and risk. The video promises a criterion that works for classes, services and even teams.
- Coupling is how much one part needs to know about another to work. Cohesion is how much the things inside a part should stay together. Both terms date from the 1970s. More knowledge between parts means a higher chance that a change here forces a change there, so coupling measures how far a change spreads (cost) and how much is touched (risk).
- A system where nothing depends on anything probably does nothing. Dependency is a problem only when it makes the system very hard to change.
- Question to ask on every change: which dependency am I creating, which am I reducing, and how much will it cost to change this later?

### The setting
One system, one small team, one database, everything published together. Four parts: enrollments, payments, classes, notifications. Outside them, a monthly financial report.

### Five types of coupling (3:25)
1. Structural: code references code (classes, interfaces, signatures). The compiler helps.
2. Data: parts depend on the same format or table. Example: the financial report reads the enrollments table directly. If a column changes, the report breaks and the computer does not show it.
3. Behavioral: depending on how another part behaves beyond its interface. Example: the enrollment confirmation shows the course price as the amount paid. Both were equal for a long time, and it is "uma suposição". "Acoplamento de suposição costuma ser descoberto em produção." A coupon breaks it.
4. Temporal: parts must be available at the same time, or run in a sequence. Example: enrollment waits for the email to be sent. If the mail server is slow, enrollment is slow. If it is down, enrollment goes down. Availability of one service becomes availability of a business capability, selling.
5. Deployment: parts reach production only together. Example: change one text in notifications and publish the whole platform.

These are "lentes". A dependency usually appears in more than one. Two parts can be tight in one and loose in another. Example: a queue between enrollment and notifications cuts temporal coupling, but both still agree on the message format and meaning, so data coupling "continua do mesmo tamanho". Asking "are they coupled?" helps little. "Melhor é perguntar: estão acoplados em quê?"

### How the coupon spread (7:13)
- Expected work: two places (enrollment applies the coupon, tables keep it).
- Payments: the charge method gets the coupon info, callers change (structural).
- Financial report: summed course prices, no longer valid (data).
- Email with the amount paid: must use the amount paid (behavioral).
- Everything ships together (deployment).
- "Foram cinco lugares pelo menos modificados e um deploy completo para implementar uma regra simples." John Ousterhout calls this change amplification.
- Adam Tornhill popularized change coupling: parts that often change together even with no diagram relating them. The Git history is the best place to see it. A dependency diagram shows what was planned, the history shows the coupling you really have. The architect should use the repository as one source of truth.

### Cost of coupling (9:30)
Vlad Khononov proposes three questions: how much one part knows about the other (strength), distance (same class, module, service, same team or different), and volatility (how often they change). Close parts with coupling and distant parts with weak coupling are acceptable. The expensive case is strong coupling between distant parts with high volatility. "O problema não é você ter acoplamento, é ter um acoplamento muito errado para partes do sistema que precisam mudar com frequência."

### Patterns and trade-offs (10:47)
Patterns control the cost of dependencies, none eliminates them. Each reduces one type and charges in another.
- Depend on an abstraction (dependency inversion, constructor injection): less knowledge of the implementation, coupling moves to the contract. Robert Martin: depend on what is most stable.
- Encapsulation and information hiding (Parnas, 1972), adapter: weaker coupling for the consumer, at the price of an extra layer and discipline.
- Events (observer, publish-subscribe): structural coupling weaker, but listeners rely on the message format and on the event being sent. No compiler warns if the format changes.
- Queues: relieve temporal coupling, at the price of eventual consistency (messages out of order, duplicated, reprocessing).
- Separate databases: reduce deployment and data coupling, but joins become network calls and consistency becomes a design problem. Contract tests help deploy one service without the other.
- With every pattern applied to the coupon case, the change would still touch enrollment, payments and notifications, with three coordinated publications instead of one. The rule stayed scattered. Missing question: what should I keep together?

### Cohesion (15:45)
- Constantine's scale, three steps: accidental (a utils package with date formatting, CPF and CNPJ validation; the whole system depends on it), logical (grouped by kind, like controllers, services, repositories; a business change spans many folders), functional (everything for one business capability stays together).
- Single responsibility: Robert Martin later reframed it as a module answering to a single actor (whoever asks for the change). In the example, finance and pedagogy are two actors.
- Invariants stay together: a class can never have more enrollments than seats. If the check is stretched across two services, one seat can go to two enrollments. Eric Evans: an aggregate protects an invariant, and what must be consistent stays inside one boundary.
- Three practical questions: does it change for the same reason? Does the change usually happen at the same time? Does it protect the same rule? Three yes answers mean they belong together.

### Boundaries (19:40)
- Boundaries are where coupling and cohesion decisions become one decision. Put strongly related things together and let the minimum cross. The logic is the same for functions, classes, modules and services, but the price changes: fixing a function boundary is a local refactor, fixing a service boundary involves contracts, data and other teams.
- Bounded context (Evans): inside one, a word has one meaning. "Curso" means what the student buys for enrollments and calendar, teacher and seats for classes.
- Splitting too much also costs. Example: a separate promotions service after the coupon trauma. The charged amount (price minus discount) crosses the network, every new discount rule changes both services, and both are published together in sequence. A strong coupling got more distance, so the team pays for a distributed system with none of the benefits: a "monólito distribuído". A well-cut modular monolith evolves more easily than badly cut microservices. First find where to cut, then decide whether a cut is a module or a service.

### Conway's law and teams (22:17)
- Melvin Conway, 1968: organizations that design systems tend to produce designs that copy their communication structures. This rarely matches the org chart.
- One team owning enrollments, payments and classes: dependencies exist but few feel them. One team per part: same code, same dependencies, but the coupon needs meetings and backlog negotiation. Technical coupling is the same, the cost is much higher.
- Claim by the author, with no source cited: "geralmente menos de 10% é código, geralmente quase 50% ou mais é tempo de espera".
- If two teams must talk constantly to implement a change, the boundaries are not good. Inverse Conway maneuver: organize teams according to the architecture you want.

### Volatility and conclusion (24:46)
- The platform began as one small team, one package, one database, which was right for that moment. With success come more people and teams, and the shared database now holds everyone. The coupling is the same as on day one, but the distance and the frequency of changes grew.
- "Aceitar um acoplamento é uma decisão com prazo de validade." Three signs it expired: small changes take longer and longer, a team often waits for others, a Git analysis shows the same parts of different teams or packages changing at the same time.
- "Desacoplar cedo demais também traz um custo que pode não se justificar." It is investing in a change that may never come. Pay for decoupling when coupling is strong, distance grows and volatility is high. If volatility is low, the coupling can stay. "Uma dívida técnica só é relevante de fato quando ela cobra juros."
- Close: high cohesion and low coupling are means. The end is a system that changes safely, with less cost and less risk. "E isso não é estética. Arquitetura é sobre economia da mudança."
- Exercise for the week: pick a module, check which of its files change together with others, and for each dependency ask what it is, how to reduce it, and what it will cost later.

## What the video does not contain
- No specific git command. The video only says the Git history shows change coupling.
- No source for the "10% code, 50% waiting" numbers.
