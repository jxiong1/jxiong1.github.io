---
layout: essay
type: essay
title: "Reflecting on Software Engineering"
# All dates must be YYYY-MM-DD format!
date: 2026-12-16
published: true
labels:
- Software Engineering
- Agile Project Management
- Design Patterns
- ICS 314
---

## I. Introduction

Now that we are near the end of this semester, I’ve learned a lot more in my ICS 314 class regarding software engineering. My first thought on software engineering was that it’s all about coding, where a programmer writes a program that completes a specific task. Although this is partially true, I realized there’s more to it, specifically when it comes to planning and design, such as Agile Project Management and Design Patterns. Of everything we covered this semester, these two topics stood out the most, not just for building web apps, but also for how useful they are in any kind of project.
<br><br><br>

## II. Agile Project Management

So what is Agile Project Management? Picture this: you and your team are working on a project, planning every single detail of a project on day one, then spending months building it, only to see the result before the deadline. In this scenario, if something breaks halfway through or a requirement is misunderstood, it’s painful and expensive to fix. Instead, Agile Project Management breaks the project down into short, repeatable cycles, where the team plans just enough to get started first, builds small working pieces, checks progress, and then adjusts future tasks as needed. The result is a faster and more flexible workflow that allows issues to be caught early and delivers real value each step of the way.

In class, we used a variant of this method, called Issue Driven Project Management (IDPM), to complete our final project—Manoa Bathroom Finder, which is a bathroom locator app that allows users to review, share, and upload the condition of each bathroom on our school campus. Specifically, we used GitHub’s built-in Projects feature that holds small tasks known as “issues” that can be defined in five different states that allow team members to observe the progress at a glance:

- **Todo** - The state in which a task waits to be started by a team member.
- **In Progress** - When a team member is actively working on a task.
- **Testing/Waiting for Deployment** - After development work is completed, a team member requests a peer to check over their work and deploy the new changes into the production environment.
- **Done** - The new changes have been verified and deployed in the production environment.
- **Canceled** - The issue or task is no longer needed, out of scope, or a duplicate, and will not be completed. Team members must document the reason behind this so that other team members will not create another similar issue.

<img width="600px" class="rounded float-start pe-4" src="../img/reflect-on-software-engineering/image.png">

In addition, the description of each issue states a checklist of clear goals that need to be implemented. See the picture below:

<img width="600px" class="rounded d-block my-3" src="../img/reflect-on-software-engineering/example-issue.png">

The project is also split into three parts, known as “Milestones,” which serve as a series of progression checkpoints. First, Milestone 1 consists of tasks such as Vercel deployment of the project, database creation, and mock pages. Then, Milestone 2 involves functional implementation of the mock pages. Lastly, Milestone 3 fixes any bugs and remaining tasks from Milestone 2, ensuring that the final product is fully functional and bug-free.

Seeing how smoothly our team coordinated and completed the project made me realize that IDPM can also be applied to many other projects, not just programming a website. For example, I can easily apply the same Agile Project Management style to my robotics project, where building a huge system all at once would become messy. Even if it’s not programming-related, the same habit of work can be used for something like organizing a huge event for an organization, writing a group research paper, etc.

## III. Design Patterns

Design Patterns is the second topic that stood out to me throughout this semester. It defines a reusable, tried-and-tested blueprint for solving a common problem in software design. Unlike a piece of code that we copy directly into multiple projects, it is an architectural plan or general approach to complete whatever we are building. Whenever we face a similar problem, we can use the same design pattern to keep our code organized, easy to read, and easy to edit.

An example of this is the Singleton Pattern, in which we only keep one shared copy of a resource in a program. This connects directly to the implementation of PostgreSQL and Prisma that we’ve used for database management. Because repeatedly opening a new database connection can overload PostgreSQL, we often use the Singleton pattern to share just one PrismaClient connection across the entire application so that we won’t hit the maximum connection limit.

After analysing how the Singleton design pattern was applied to both PostgreSQL and Prisma, I recognised that design patterns are not specifically for developing websites. Rather, the Singleton pattern defines how we utilize tools such as PostgreSQL and Prisma. Hence I am able to apply the Singleton pattern to any software. For instance within my robotics work, I can use it to ensure there is just one common controller, part of the code which issues orders to, and collects information from, a robot. Similarly, I can use Singleton patterns in both computer games and other computer programs to ensure that volume and display brightness remain synchronised throughout, rather than having multiple versions of these settings which may not correspond with each other. Beyond IT, industries including architects and engineers also use the Singleton principle, using established templates rather than designing something entirely new for every project. Whilst web related technology continues to evolve, I can use my knowledge of design patterns to support me with a wide range of projects.

## IV. Conclusion

Looking back, my idea of software engineering has changed a lot since the beginning of this semester. At first, I assumed that software engineering was about writing code to make a program work. While coding is still a big part of software engineering, building big projects like the “Manoa Bathroom Finder” showed me that good software engineers must have great planning and organizational skills in order to achieve the goal of the project. Using Agile Project Management taught me how to break a project down into small, bite-sized pieces with clear goals and checkpoints so a team can stay on track. Learning Design Patterns showed me that good software engineers do not solve problems from scratch; they rely on proven blueprints like the Singleton pattern to keep projects structured and reliable. Even though we practiced these concepts while building a website, the ideas are not limited to building websites. They have just as much useful application in robotics, other software development, or even organizing large events. These are the skills that I can apply in real life even after it was initially taught in my ICS 314 class.

*AI used for grammar check and corrections.*