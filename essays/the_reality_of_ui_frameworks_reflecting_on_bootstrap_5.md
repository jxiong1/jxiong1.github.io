---
layout: essay
type: essay
title: "The Reality of UI Frameworks: Reflecting on Bootstrap 5"
# All dates must be YYYY-MM-DD format!
date: 2026-10-08
published: true
labels:
  - Software Engineer
  - Bootstrap 5
  - Software development
  - UI Frameworks
---

<figure class="figure float-start pe-4" style="width: 400px;">
  <img src="../img/uhm_bootstrap.png" class="figure-img img-fluid rounded" alt="Webpage built with Bootstrap 5">
  <figcaption class="figure-caption">Figure 1: An UHM webpage layout I recreated using Bootstrap 5.</figcaption>
</figure>

## The Purpose of UI Frameworks

The process of learning the user interface framework may be as complex as learning a programming language. It requires memorizing many classes, grids, and components. Yet HTML and CSS are natively supported in browsers. So why do developers use Bootstrap 5? The hours spent on studying the framework are well-invested due to the following aspects.

- **Development Speed and Shortcuts:** Building responsive layouts from scratch usually involves writing lots of boilerplate css, trying out different screen widths and cross-browser testing. Frameworks abstract away some of the rework by giving you classes that do most of the heavy lifting. Here's an example of trying to center a div both vertically and horizontally with some padding. First with raw css, then with bootstrap 5.

```html
<!-- Raw CSS approach requires a separate stylesheet with custom selectors -->
<div class="centered-box">Content</div>
```

```html
<!-- Bootstrap 5 utility class shortcut -->
<div class="d-flex justify-content-center py-4">Content</div>
```

This shortcut approach eliminates constant context-switching between HTML and CSS files, saving significant time during page construction.

- **Standardization and Code Maintainability:** When more than one developer works on a custom CSS codebase they have to follow some conventions otherwise stylesheets will bloat with duplicated rules. UI frameworks give a standard vocabulary so that everyone uses the same terms:

```html
<!-- Every team member uses the same standardized grid classes -->
<div class="row g-3">
  <div class="col-md-6">Column 1</div>
  <div class="col-md-6">Column 2</div>
</div>
```

This drastically reduces the need to write custom `.css` files. With shorter, standardized codebases, onboarding new team members is effortless and long-term maintenance becomes much faster.

- **Thinking in Block Structures:** The frameworks let you use some abstract visual rules (floats, margins, flex etc.) defined in an external file. Instead, you can think of your layout being built from modular blocks. The markup makes it clear what is going on in terms of layout.

- **When Raw HTML and CSS Are Better:** Despite the benefits, frameworks are not a panacea. Vanilla HTML/CSS is better when building custom UIs (where overriding framework classes is more effort than writing your own CSS), on performance-critical applications where the extra layer of abstractions is a problem, or for small projects, where the native CSS grid and flex are sufficient.

## My Experience with Bootstrap 5

When I started working with web development, Bootstrap 5 was my main framework. I remember that at first, I couldn’t grasp all the utility classes, and I thought it would be much easier to write my own CSS code. However, subsequently, I discovered how it helps when there is a need to create HTML code. It actively reduces the amount of time you spend on developing sites by providing a lot of useful classes and simplifying the process of creating your own CSS code. The framework helped me a lot when I needed to build HTML blocks.

The most essential moment that made me realize the benefits of Bootstrap 5 was probably the moment I understood the framework as a whole. Actually, it is not necessary to memorize the Bootstrap classes. Instead, it is possible to treat their blocks as “words” in a programming language and build your pages block by block. This way, there is no need to configure anything or write additional CSS code for centering elements or creating a responsive design — it is all built into the framework.

## My Current Approach to Web Development

Moving forward, my plan is to exploit the UI frameworks, but not to depend on them for every case. I will continue to use Bootstrap 5 for faster prototyping and collaboration because it reduces the amount of code needed and standardizes the code across the team. However, I intend to develop my knowledge of native CSS and know when to apply it instead of a framework. Thus, I will be able to choose the most appropriate tool for a specific situation and be more productive

<small>AI Used for Grammar Corrections</small>