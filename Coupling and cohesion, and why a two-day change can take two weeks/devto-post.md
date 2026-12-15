---
title: "Coupling and cohesion, and why a two-day change can take two weeks"
published: false
description: "Coupling and cohesion explained from scratch: five kinds of coupling, why design patterns swap one kind for another, how to find the real coupling in your git history, and when decoupling too early costs more than it saves."
tags: softwarearchitecture, softwareengineering, programming, architecture
---

A developer estimates a new feature at two or three days. It takes two or three weeks. The rule was simple, but the change touched four or five places in the code, and only two of them had anything to do with the feature.

That is how Elemar Jr opens his video [Acoplamento e coesão: o custo escondido das dependências](https://www.youtube.com/watch?v=H5uaRt1n8ew) (in Portuguese, on his channel ElemarJR TV). His example is a course platform that adds discount coupons. The developer was not incompetent and the code was not ugly. The cost came from dependencies, and the video gives a vocabulary to talk about them. This article follows the parts I found most useful, with a different example so you can see the ideas outside his scenario.

## Coupling and cohesion from scratch

Coupling is how much one part of a system needs to know about another part to work. Cohesion looks inside a part and asks whether the things in it belong together. Both terms have been in use since the 1970s.

Elemar gives a second definition that I find more useful. The more one part knows about another, the more likely a change in one forces a change in the other. So coupling measures how far a change spreads, which tells you what it costs and how risky it is.

Coupling is not a defect by itself. A system where no part depends on another probably does nothing. A dependency becomes a problem when it makes the system hard to change in practice. Elemar suggests asking three questions each time you touch the code. Which dependency am I creating? Which one am I reducing? How much will it cost to change this later?

## An example to hold on to

Imagine a small online bookstore. It is one application with one database and one team. It has orders, payments, inventory and notifications, and outside those, a sales report that runs every month. The business asks for a new rule. Orders above a certain amount get free shipping, and smaller orders pay a flat fee. The estimate is two days, because orders only need to calculate the fee.

## Five kinds of coupling

Elemar splits coupling into five kinds. Each one is a lens for looking at a dependency.

Structural coupling is one piece of code referencing another. Orders calls a method in payments to charge the customer. If that method's signature changes, orders has to change too. This kind is the easiest to handle because the compiler tells you.

Data coupling is two parts depending on the same format or the same table. The sales report reads the orders table directly. It never calls the orders code, but if someone renames a column, the report breaks. Nothing warns you in advance.

Behavioral coupling is depending on how another part behaves, beyond the interface it exposes. The confirmation email prints the order total as the amount paid. That works as long as the two numbers are equal, and no contract says they have to be. Once a shipping fee exists, they differ. Elemar calls this an assumption, and assumptions tend to be discovered in production.

Temporal coupling is needing another part to be available at the same time, or needing work to run in a fixed order. If orders waits for the mail server to confirm that an email went out, a slow mail server makes orders slow, and a mail server that is down can take orders down with it. The availability of one service becomes the availability of selling.

Deployment coupling is parts that only reach production together. Someone fixes a line of text in a notification template, and the whole application ships again.

One dependency often shows up in more than one kind, and two parts can be tight in one kind and loose in another. Put a queue between orders and notifications. Orders drops a message and moves on, so the temporal coupling goes down. Both sides still have to agree on the format of the message and on what it means, so the data coupling stays the same size. That is why Elemar says asking whether two parts are coupled helps little, and asking what they are coupled in helps a lot more.

Now run the bookstore rule through these lenses. Orders has to calculate the fee. Payments has to receive it, which is structural. The sales report has to sum something other than the item prices, which is data. The email has to print the amount paid, which is behavioral. Everything ships in one deploy. That is four places and one full release for a single rule, and only the first one is really about shipping. John Ousterhout calls this change amplification, as Elemar mentions in the video: a change that looks small in intent touches many places.

<!-- TODO (Gustavo): confirm this paragraph is your own experience, or remove it. It comes from the LinkedIn base text, which another assistant wrote. -->
I have lived this in a pull request. The rule looked simple, and the review found config in cache, a default value hiding a missing key, and a decision being recalculated in a later step. None of it showed up in the diagram.

## Design patterns swap one coupling for another

Elemar's view is that most design patterns exist to control the cost of dependencies, and that none of them removes it. Each one reduces one kind of coupling and charges for another.

Depending on an abstraction, such as an interface passed into a constructor, reduces what a part knows about the implementation. The coupling moves from the implementation to the contract. If the interface changes, you still change the caller. Robert Martin's rule of thumb, as Elemar quotes it, is to depend on what is most stable.

Events weaken the structural coupling, because the publisher no longer references its listeners. In exchange, every listener relies on the format of the event and on the event being published at all. If the format changes, no compiler warns you.

Queues relieve temporal coupling. Producer and consumer do not need to be up at the same time. The bill arrives as eventual consistency, with messages that can come out of order, arrive twice or need reprocessing.

Separate databases reduce data and deployment coupling, since nobody reads anyone else's tables. Calls that used to be a join become network calls, and consistency between the databases becomes a design concern. Contract tests then help confirm that what one service expects from another still holds.

Elemar asks what would have happened to the coupon change if the platform had applied every one of these patterns. The enrollment, payment and notification parts would still need changes, only now as three coordinated publications instead of one. The patterns changed the type of coupling, but the rule stayed scattered. The missing question was what should be kept together.

## Cohesion decides what stays together

Elemar sums up cohesion in three questions. Does this change for the same reason? Will changes usually happen at the same time? Does the change protect the same rule? If all three answers are yes, the pieces belong in the same part. If not, they are together by accident.

He describes three levels, from worst to best. Accidental cohesion puts things together by chance, like a utils package with date formatting and tax ID validation. The whole system ends up depending on it, so any change there spreads everywhere. Low cohesion inside a part creates coupling around it. Logical cohesion groups things because they are the same kind, like controllers, services and repositories. It separates business details from technical ones, but a single business change then touches files in several folders. Functional cohesion keeps everything that contributes to one business capability together: the rules, the data and the validation, with the layers inside the capability.

He adds invariants to the picture. An invariant is a condition that must always hold, such as a class never having more enrollments than seats. If the check is split across two services, two people can be confirmed for the same seat. What has to be consistent should live inside one boundary.

## What coupling costs, in three dimensions

Elemar borrows a model from Vlad Khononov's Balancing Coupling in Software Design, which looks at coupling along three dimensions. The first is strength, meaning how much one part knows about the other. The second is distance, meaning whether the parts sit in the same class, the same module or different services, and whether one team or several maintains them. The third is volatility, meaning how often the parts change.

Strong coupling between close parts is acceptable. Weak coupling between distant parts is also acceptable. The expensive case is strong coupling between distant parts that change often.

Distance includes people. Melvin Conway wrote in 1968 that organizations design systems that copy their communication structures. Elemar's example is the same code and the same dependencies owned by one team or by three. With three teams, a feature that touches all of them needs meetings, backlog negotiation and waiting. The technical coupling is unchanged and the cost goes up. He says less than 10% of the cost of a feature is code and about 50% or more is waiting time, and he does not cite a source for those numbers in the video.

## Find the real coupling in your git history

Adam Tornhill popularized the idea of change coupling, which is parts that change together often even when no diagram connects them. Elemar's advice is to treat the repository as one source of truth. A dependency diagram shows the dependencies someone planned. The git history shows the coupling that exists.

The video describes the idea without a command. This one counts, for every pair of files, how many commits changed both:

```
git log --since="6 months ago" --name-only --format="@%h" | awk '/^@/{n=0;next} NF{f[n++]=$0; for(i=0;i<n-1;i++) p[f[i]" | "f[n-1]]++} END{for(k in p) print p[k], k}' | sort -rn | head -20
```

The pairs at the top are candidates for hidden coupling. On repositories with very large commits the number of pairs grows fast, so filter out bulk changes such as formatting or renames first.

Elemar also lists three signs that an accepted coupling has expired. Small changes take longer and longer. A team often waits for another one. The git history shows the same parts, in different teams or packages, changing at the same time.

## Decoupling too early also costs

Elemar's counterexample is a team that creates a separate promotions service after the coupon change. Enrollment still depends on the coupon, and now the formula for the amount charged crosses the network. Every new discount rule changes both services, and both must be published together, in order. The team took a strong coupling and increased the distance, so it pays the costs of a distributed system without the benefits. He calls this a distributed monolith, and says a well-cut modular monolith is easier to evolve than a badly cut set of microservices. The order of decisions matters. First you find where to cut. Then you decide whether that cut becomes a module or a service.

His rule is to pay for decoupling when the coupling is strong, the distance is growing and the volatility is high. If volatility is low, the coupling can stay where it is. In his words, a technical debt only matters when it charges interest.

Elemar ends the video with an exercise for the week. Pick one module in your system and check which of its files change together with files from other modules. For each dependency you find, ask what it is, how it could be reduced, and what it will cost to deal with later.

## Sources

- Elemar Jr, [Acoplamento e coesão: o custo escondido das dependências](https://www.youtube.com/watch?v=H5uaRt1n8ew) (ElemarJR TV, YouTube, December 2026, in Portuguese)
- Vlad Khononov, [Balanced Coupling](https://coupling.dev/) and the book Balancing Coupling in Software Design
