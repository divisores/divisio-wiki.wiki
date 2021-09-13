# Intro

Here are presented some of the development techniques, tools, best practices, architectural patterns and guidelines gathered from different sources, and recommended by us.

Everything below should be seen as a recommendation. Keep in mind that different projects have different requirements, so any pattern mentioned in this readme can be replaced or skipped if needed.

# Architecture

## Fundamentals

When we talk about software architecture we have to understand 4 different dimensions, allowing us to have both a comprehensive and detailed view of a solution's architecture:

### Non-functional requirements

Defines our system's success criteria; agnostic to system's functionalities

<div style="display: flex; align-items: center; justify-content: center; padding: 20px 0">
  <img src="https://i.ibb.co/KrL4mYB/nonfunctional.png" alt="non-functional-requirements-examples" width="60%" />
  <img src="https://i.ibb.co/KyrgGtP/businessdirection.png" alt="business-direction" width="60%" />
</div>

Further readings:

- [Non-functional Requirements in Software Engineering](https://www.geeksforgeeks.org/non-functional-requirements-in-software-engineering/)
- [Quality attributes in Software Architecture](https://medium.com/@nvashanin/quality-attributes-in-software-architecture-3844ea482732)

### Structure

Refers to the type of architectural style in which the system is implemented

### Architectural decisions

Defines how a system should be built within a given structure; guides the development team on what is and is not allowed

### Design patterns

Typical solutions to common problems in software design; each pattern is like a blueprint that you can customize to solve a particular design problem in your code, and they are classified into 3 different groups:

- **Creational patterns:** provide object creation mechanisms that increase flexibility and reuse of existing code.
- **Structural patterns:** explain how to assemble objects and classes into larger structures, while keeping the structures flexible and efficient.
- **Behavioral patterns:** take care of effective communication and the assignment of responsibilities between objects.

Check [this link](https://refactoring.guru/) for more information and examples on how and when to apply the different design patterns in your project

## Architectural Styles

Understanding the advantages and disadvantages of each architectural style is essential for a more suitable choice for each context. Every architectural decision is a trade-off, there is no perfect architectural decision.

<div style="display: flex; align-items: center; justify-content: center; padding: 20px 0">
  <img src="https://i.ibb.co/bX95Lfv/comparative.png" alt="comparing-architectural-styles" width="60%" />
</div>

The **architectural quantum** is the smallest possible item that needs to be deployed in order to run an application.

### Monolith

Characterized by the single deployment of all code; includes the following architectural styles:

- **Layered architecture**
  - Each layer performs a specific role in the application; it is very popular given its simplicity, familiarity and low cost; examples are web applications in general.
  - [DDD (Domain-driven Design)](https://khalilstemmler.com/articles/categories/domain-driven-design/)
  - TDD (Test-driven Design)

<div style="display: flex; align-items: center; justify-content: center; padding: 20px 0">
  <img src="https://i.ibb.co/RjwyQnG/layers.png" alt="layered-architecture" width="60%" />
</div>

- **Pipeline architecture**
  - A pipeline architecture is a style whose topology consists of pipes and filters elements. Pipes form the communication channels between filters. Each pipe is typically unidirectional and end-to-end. Filters are self-contained elements, independent of other filters, and are generally stateless. They perform a single task, being able to act as producers, transformers, testers, or consumers; some examples of solutions are the pipe of Unix systems and solutions that involve data extraction, transformation, and loading (ETL)
- **Microkernel architecture**
  - Application logic is split between independent plug-ins and the core core system, providing extensibility, adaptability and isolation of application features and custom processing logic; a good example is VSCode

### Distributed

Characterized by multiple deployment units connected through remote access protocols; includes the following architectural styles:

- **Microservices architecture**
  - Each service must include all the parts necessary for its operation independently, including databases and
    other services; workflow-oriented applications are typical application contexts.

<div style="display: flex; align-items: center; justify-content: center; padding: 20px 0">
  <img src="https://i.ibb.co/KF4Ccd3/microservices.png" alt="microservices-architecture" width="60%" />
</div>

- **Event-driven architecture**
  - Uses events to trigger and communicate between decoupled services
  - [Understanding Node.js Event-Driven Architecture](https://www.freecodecamp.org/news/understanding-node-js-event-driven-architecture-223292fcbc2d/)

# Development Principles

## Clean Code

Clean Code is a technique that establishes a set of best practices and guidelines on how to develop code that is easily understood, written and maintained by developers. The goal is to ensure code quality and scalability.

Read more:

- [Clean Code: A Handbook of Agile Software Craftsmanship](https://www.amazon.com/s?k=clean+code&__mk_pt_BR=%C3%85M%C3%85%C5%BD%C3%95%C3%91&ref=nb_sb_noss_2)
- [10 common broken rules of clean code](https://www.kamilgrzybek.com/clean-code/10-common-broken-clean-code-rules/)
- [Clean Code JavaScript](https://github.com/ryanmcdermott/clean-code-javascript)
- [Clean Code TypeScript](https://github.com/labs42io/clean-code-typescript#table-of-contents)
- [Cleaner Code with Async/Await Tutorial](https://khalilstemmler.com/articles/async-return-values-tutorial/)

## KISS ("Keep it Simple, Stupid")

The KISS principle states that most systems work best if they are kept simple rather than made overly complicated. A common problem among software engineers and developers today is that they tend to over complicate problems.

## YAGNI ("You Aren't Gonna Need It")

It is a practice in software development which states that features should only be added when required. This helps developers avoid wasted effort on features that are assumed to be needed at some point.

Read more:

- [Martin Fowler: Yagni](https://martinfowler.com/bliki/Yagni.html)

## DRY ("Don't Repeat Yourself")

In [The Pragmatic Programmer](https://www.amazon.com/s?k=the+pragmatic+programmer&i=stripbooks&ref=nb_sb_ss_ts-doa-p_1_10), DRY is defined as "Every piece of knowledge must have a single, unambiguous, authoritative representation within a system.". In summary, this means you shouldn’t need to update in parallel multiple things when one change occurs.

Go further:

- [Why DRY?](https://blog.ploeh.dk/2014/08/07/why-dry/)
- [DRY, KISS, YAGNI](https://www.youtube.com/watch?v=5yJ_cAUrpQc)

## SOLID

SOLID is an acronym of 5 OOP (Object-oriented programming) principles for improving software design and architecture, making them easier to maintain, scale, and test.

- **S - Single-responsiblity Principle:**
  "A class should have one and only one reason to change, meaning that a class should have only one job."

- **O - Open-closed Principle:**
  "Objects or entities should be open for extension but closed for modification."

- **L - Liskov Substitution Principle:**
  "Let q(x) be a property provable about objects of x of type T. Then q(y) should be provable for objects y of type S where S is a subtype of T."

- **I - Interface Segregation Principle:**
  "A client should never be forced to implement an interface that it doesn’t use, or clients shouldn’t be forced to depend on methods they do not use."

- **D - Dependency Inversion Principle:**
  "Entities must depend on abstractions, not on concretions. It states that the high-level module must not depend on the low-level module, but they should depend on abstractions"

Go further:

- [Object Oriented Programming with TypeScript](https://dev.to/kevin_odongo35/object-oriented-programming-with-typescript-574o)
- [Princípios SOLID em uma API REST com Node.js e TypeScript](https://www.youtube.com/watch?v=vAV4Vy4jfkc)

# Boilerplates

## MVPs / Small-sized projects

### Overview

TO-DO

[Check out this boilerplate's repository](https://github.com/divisioinc/divisio-backend-node-architecture-boilerplate)

### Project Anatomy

```
├── /src/
│   ├── /domain/
│   ├── /data/
│   ├── /infra/
│   ├── /presentation/
│   ├── /main/
│   ├── /util/
```

- **Src**
  - Source of the server code
- **Domain**
  - Enterprise core business layer such as entities and use-cases
- **Data**
  - Business rules will lives where usecases are implemented
- **Infra**
  - Implementation of the data layer from where data will be resolved. Frameworks, ORM's (Ex: Sequelize) and tools such as mailing or logging code etc.
- **Presentation**
  - Presentation layer. Who will consume the usecase needed to implement the feature such as (Login, Signup, Etc)
- **Main**
  - The main layer. Our _composition root_ responsible to compose all layers to implement the feature componsing the controllers instance. Also, well web server configurations such as express, apollo, etc.
- **Util**
  - Helpers files (Formatters, Parsers, etc)

TO-DO

1. Error Handling
2. Testing
3. Logging
4. Health Monitoring
5. Tools

## Medium/Large-sized projects

DOING
