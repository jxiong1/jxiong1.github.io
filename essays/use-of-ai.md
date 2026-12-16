---
layout: essay
type: essay
title: "My Use of AI in Software Engineering"
# All dates must be YYYY-MM-DD format!
date: 2026-12-15
published: true
labels:
- Artificial Intelligence
- Software Engineering
- ICS 314
---

<img width="400px" class="rounded float-start pe-4" src="../img/use-of-ai/image.jpg">

## I. Introduction

In recent years, AI has made great advances in both understanding human instructions and performing specific tasks such as programming. This progress has also triggered one of the greatest fears surrounding AI: the possibility of taking over jobs such as software engineering. In my opinion, AI is a great tool that can and should be used to achieve high-quality software engineering. For example, in my ICS 314 class, I used it extensively to plan, test, and ask questions regarding the development, deployment, and structure of building an application.

## II. Personal Experience with AI

Below is my personal experience with using AI in ICS 314:

- **Experience quizzes:** In experience quizzes such as E18, I used AI to check the logic of my functional programming, since I was accustomed to object-oriented programming and initially had trouble understanding the declarative logic behind it. I found that AI was very helpful in visualizing functional programming logic by providing examples such as analogies. Eventually, I was able to do functional programming on my own without the help of AI.
- **Practice quizzes and quizzes:** In practice quizzes, I asked AI for built-in functions in programming languages such as TypeScript that could help me complete the objective of the quiz more easily. I then asked for example use cases, used the function it recommended, and applied it on my own to complete the quiz.
- **Essays:** I used AI to spell-check my writing. I also used it to generate `README` files after I finished writing later essays to save time.
- **Final project:** AI was used extensively for generating test cases for Playwright testing. I also used it to answer questions regarding Vercel deployment and setting up databases.
- **Learning a concept / tutorial:** AI was used to provide examples and analogies on specific concepts to help me visualize them and see their practical applications.
- **Answering a question in class or in Discord:** AI was not used to answer these questions because they were usually non-technical, for which I rarely use AI.
- **Asking or answering a SMART question:** Since SMART questions were tied to my own context rather than general technical topics, I did not use AI to create or answer them.
- **Coding examples and explaining code:** Whenever I analyzed code from other people, I used AI to create examples and analogies to help me understand it better, and I was eventually able to pick up the concepts and use them on my own.
- **Writing code:** AI was used to create repetitive code, such as creating an array from a database schema or recreating another function with small tweaks based on code I had previously made.
- **Documenting code:** AI was extremely useful for documenting code, especially on an assignment where I had already asked it for help, since it had all the necessary context to document the code and generate a proper `README` file.
- **Quality assurance:** Using prompts such as *"What’s wrong with this code?"* or *"Fix the ESLint errors in this code,"* I used AI to properly structure my code and fix ESLint errors, thereby saving time that I could use for brainstorming and development during an assignment.

## III. Impact on Learning and Understanding

Generally speaking, using AI as a learning aid allowed me to further my knowledge of new programming paradigms. Having already used object-oriented programming (OOP) before starting ICS 314, I initially struggled to adapt to the approach needed to complete functional programming tasks (e.g., E18). Using AI to help me re-express imperative code as functional code—by providing explanations and drawing diagrams—supported my adaptation. Consequently, by endeavoring to understand why particular functions (`map`, `filter`, and `reduce`) behaved in certain ways, I was able to produce functional code in TypeScript on my own.

While using AI to obtain information on TypeScript’s built-in functions assisted me in furthering my knowledge of the language, it did not bypass my own problem-solving activities while learning. However, AI only supported my learning when I actively engaged with the material. On occasions where I simply used AI to automatically reformat code to meet ESLint requirements or to repeatedly generate arrays, AI saved me time, but it did not support my learning.

## IV. Practical Applications

Beyond in-class work, AI has many real-world applications. For example, I have used it extensively throughout my robotics hobby to help me understand ROS 2 structures, integrate device drivers, and set up Linux machines. AI is also a great tool for computer vision, which involves training a deep learning model to identify and track objects using a camera; this is especially useful in robotics projects for automation. However, challenges do arise regarding the security and privacy of AI. One thing I learned in my AI security course is that AI can be easily manipulated by attackers through poisoning training data, which causes the model to produce the attacker's desired behavior when trained on that compromised data. For example, if an attacker mislabels a picture of a stop sign as a speed limit sign in the training data, the model will learn to misclassify it. When the model is deployed in the real world (e.g., in autonomous vehicles), it might read a stop sign as a speed limit sign, which can be disastrous.

## V. Challenges and Opportunities

One of the greatest challenges I encountered in this course was the potential over-reliance on AI when completing assignments. Due to tight time constraints on some assignments and natural human laziness, it is always tempting to copy the exact code provided by AI directly into the project I am working on. To counter this, I often type my own code based on the AI-generated example, and for any parts I do not understand, I ask AI follow-up questions to explain further.

A great time to start preparing for the integration of AI into software engineering is during the education phase, when students first begin learning programming languages. One way to integrate AI into software engineering education is by teaching prompt engineering, where students learn how to write effective prompts for a large language model (LLM) to get the exact output they need. Students can then use those prompting skills to ask the LLM to provide a step-by-step guide on accomplishing a task rather than completing it for them. This allows them to learn faster, using AI as a personal instructor that can guide them through specific topics at their own pace.

## VI. Comparative Analysis

Compared to conventional ways of learning—such as consulting documentation and querying communities like Stack Overflow and Discord—AI provides fast and customized assistance. However, for core technical details (such as setting up and analyzing APIs), I find official documentation to be the most reliable and accurate source of information. Similarly, Stack Overflow and community groups such as Discord continue to be valuable resources for course-specific topics and nuanced issues.

AI does provide better functionality than conventional sources for dynamically translating information. Rather than scanning numerous online posts to locate a suitable example relating to my issue, I could use AI to ask focused follow-up questions, obtain tailored examples (such as analogies based on my knowledge of object-oriented programming), and immediately run short pieces of code to evaluate whether they worked before adding them to my own project.

## VII. Future Considerations

As artificial intelligence becomes more widely adopted in both academia and industry, developers are increasingly moving away from manually writing boilerplate code templates and instead defining problems for AI to solve before evaluating its outputs. Going forward, software engineering education should provide students with clear guidelines on how to effectively utilize AI to support their work, including using automated testing frameworks (such as Playwright) to verify AI-produced code and setting clear expectations around transparent AI usage. Looking ahead, I see AI as my co-developer in pair programming, checking my work as I code to prevent mistakes and save significant time. This will allow me to explore new codebases and accelerate test case creation while still maintaining full control over both the design and validation of the software.

## VIII. Conclusion

From my experience in ICS 314, I learned that AI does not replace software developers, nor can it automatically create high-quality software on its own. Rather, it can be used effectively to boost our capabilities. Using AI tools to help me understand, test, auto-correct, and produce documentation for my code, while carrying out key analytical tasks myself—allowed me to both learn and build higher-quality software more effectively.

*AI Used for grammar check.