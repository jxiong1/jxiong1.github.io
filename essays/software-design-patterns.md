---
layout: essay
type: essay
title: "Software Design Patterns"
# All dates must be YYYY-MM-DD format!
date: 2026-12-03
published: true
labels:
- Design Patterns
- Software Engineering
- TypeScript
---

<img width="400px" class="rounded float-start pe-4" src="../img/design_patterns/design_patterns.jpg">

Initially when learning how to code, my focus was largely on ensuring that code executed successfully to deliver required functionality. Rarely did I consider how various elements within a project interacted with each other – nor did I consider what a particular file might look like in six months’ time. Often I would directly retrieve data within a UI to satisfy requirements. To synchronise information between different areas of a project I would create arbitrary links to trigger updates. Whilst this works well for basic scripts and single files, as applications become more complex (or other people begin to work on your code), these arbitrary approaches lead to messy, duplicated code.

## Patterns

Understanding software design patterns has helped me recognise that many commonly used web tools already utilise design patterns ‘behind-the-scenes’. Once aware of common design pattern terminology, I began to see numerous examples of patterns being applied in my own code – such as:

### Observer (Publish-Subscribe)

Whenever applications respond to user interaction (for example) or external events – without directly linking each listener to the source of those events – they are applying some form of Observer pattern. For example, both React and TypeScript utilise state management hooks, and event listeners to subscribe to updates from a subject – allowing components to autonomously re-query and re-render themselves when changes occur.

### Model-View-Controller (MVC) and separation of concerns

Separating out database models, back-end processing and front-end views within a web-based application ensures that data validation is kept distinct from display. Whilst working with UI tools (such as Bootstrap 5) and back-end APIs I was able to restructure web pages without needing to re-implement data retrieval and validation processes thanks to this separation of concerns.

### Singleton

On a server, repeatedly establishing fresh database connections for each HTTP request soon leads to resource issues. To avoid this, a common approach is to provide a centralised, centrally managed, instance of a database client (for example a single PrismaClient or connection pool) which is then used consistently by all areas of an application – avoiding unnecessary duplicate database connections.

### Factory and strategy

When applications require different objects to be created (depending, for example, on user type, file type and/or login method), patterns help to hide the process of determining which object(s) to create. This avoids creating extensive, error-prone sequences of if/else statements throughout a code-base.

## Common language

As discussed above, design patterns also provide a powerful means of communicating effectively – particularly within teams. Rather than painstakingly describing from-scratch how a complex multi-file system should be organised (and still risking differing interpretations), patterns allow developers to simply state – for example – that “we should implement an Observer pattern to manage information updates” or "let's isolate this behind an Adapter so the third-party API doesn't leak into our core types". This instantly conveys both what will be done, and key details about how components should interact – along with any compromises.

As with tools such as ESLint (to enforce common coding rules) and TypeScript (to add typed variables), design patterns ease the burden on developers. They provide a common understanding to help guide where new code should be implemented and how existing code components should interact.

## Over-engineering

As with many novice developers, sometimes I attempt to apply newly learnt design patterns to projects where they are not actually required. It is easy to unnecessarily over-engineer even basic functionality (for example implementing multiple layers of factory and adaptor objects) simply to give the impression that you are developing ‘enterprise-level’ software.

Whilst over-abstracting can complicate debugging of relatively simple code, good practice is not about cramming as many design patterns as possible into a code-base. Instead, patterns should be applied where appropriate – to organise code as complexity requires. Adding multiple layers of abstraction around a simple function does not help – it just adds unnecessary complication.

## Going forward

Whilst initially learning about design patterns, I focused largely on understanding their theoretical descriptions – often in preparation for assessments. Going forward however, I intend to use patterns more practically. Specifically, I will intentionally apply them to support well-defined, extensible systems where required. And where possible, I will aim to maintain simplicity in my code.