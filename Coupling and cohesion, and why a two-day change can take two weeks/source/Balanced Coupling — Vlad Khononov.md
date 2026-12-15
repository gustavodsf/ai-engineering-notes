# Balanced Coupling (Vlad Khononov)

Source: https://coupling.dev/
Author: Vlad Khononov (author of Balancing Coupling in Software Design)
Date: undated site
Verified: page loaded and read on 14 December 2026

## Key points

- Balanced Coupling is a framework for modular software design. It is built on over 50 years of software engineering insights and meant to guide design decisions with "one formula and an understanding of three key dimensions of coupling".
- Coupling is "any dependency between two components of a system". The design of that dependency defines the likelihood that a change in one component requires a change in the other.
- Cohesion is "the good coupling". It is a design that locates components that have to change together, because of the business domain, close to each other. High cohesion happens when components that share considerable knowledge sit at low distance, which makes co-evolution cheap.
- The classical taxonomies are Module Coupling and Connascence. Balanced Coupling adds three explicit dimensions: integration strength, distance and volatility.
- The model says the vast majority of design patterns, architectural styles and engineering principles can be explained through it.
- On microservices: "microservices are modularity at a higher level of abstraction". Many microservice refactorings ended up as distributed monoliths. The model analyzes the knowledge shared across service boundaries to check whether a distributed design heads toward modular services or a "distributed big ball of mud".
- Khononov says he built the model after leading a failed microservices-based project.

## Takeaway

The three dimensions match the three questions Elemar Jr takes from Khononov in the video: how much one part knows about another, how far apart they are, and how often they change. Cohesion is the case where shared knowledge meets short distance.

## Not read

The Adam Tornhill and CodeScene material on change coupling was not fetched (the CodeScene pages returned errors). The change-coupling idea in the article rests on how Elemar describes it in the video.
