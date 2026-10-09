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

## The Purpose of UI Frameworks

Learning a UI framework can feel almost as complicated as learning a new programming language. Memorizing hundreds of class names, grid systems, and component structures takes real time and effort. Given that raw HTML and native CSS are built directly into every browser, it is reasonable to question why developers bother using tools like Bootstrap 5. However, the time invested yields key software engineering benefits:

- **Development Speed and Shortcuts:** Building responsive layouts from scratch requires writing extensive boilerplate CSS, testing multiple screen sizes, and managing cross-browser quirks. Frameworks provide built-in shortcuts that drastically speed up the development process. For example, centering a container with vertical padding in raw CSS versus Bootstrap 5:

```html
<!-- Raw CSS approach requires a separate stylesheet with custom selectors -->
<div class="centered-box">Content</div>
```

```html
<!-- Bootstrap 5 utility class shortcut -->
<div class="d-flex justify-content-center py-4">Content</div>
```

This shortcut approach eliminates constant context-switching between HTML and CSS files, saving significant time during page construction.

- **Standardization and Code Maintainability:** When multiple developers work on a custom CSS codebase without strict conventions, stylesheets quickly become bloated with duplicate rules, specificity conflicts, and dead code. UI frameworks establish a standardized vocabulary across team members:

```html
<!-- Every team member uses the same standardized grid classes -->
<div class="row g-3">
  <div class="col-md-6">Column 1</div>
  <div class="col-md-6">Column 2</div>
</div>
```

This drastically reduces the need to write custom `.css` files. With shorter, standardized codebases, onboarding new team members is effortless and long-term maintenance becomes much faster.

- **Thinking in Block Structures:** Rather than managing abstract visual rules like floats, margins, and flex properties in an external sheet, frameworks allow developers to treat layout design as assembling modular blocks. The markup clearly expresses its layout intent directly where the HTML lives.

- **When Raw HTML and CSS Are Better:** Despite these advantages, frameworks are not a one-size-fits-all solution. Raw HTML and native CSS remain superior choices when building bespoke designs with unique visual identities (where overriding framework styles takes more work than writing custom code), performance-critical sites where extra framework weight is unacceptable, or small projects where native CSS Grid and Flexbox are already sufficient.

## My Experience with Bootstrap 5

When I first began working with web development, Bootstrap 5 was the primary framework I used. At first, the sheer number of utility classes felt overwhelming, and I wondered if writing custom CSS would simply be easier. However, I soon realized how much time it saved me when working on HTML structures. The utility classes offered immense help by providing shortcuts that streamlined repetitive tasks and drastically reduced the time it took to finish building a page layout.

The true turning point in my understanding came when the framework "clicked" for me. Instead of trying to memorize class names individually, I started seeing Bootstrap as a block structure. It became a way of simply "saying what I mean" directly inside the HTML markup. Needing a responsive grid or centered layout was no longer a matter of writing custom rules in a separate file; I could just assemble the blocks directly.

## My Current Approach to Web Development

Moving forward, my goal is to leverage UI frameworks effectively without over-relying on them for every scenario. I continue to use Bootstrap 5 for rapid prototyping and collaborative projects because it provides shorter code and keeps layouts consistent across team members. At the same time, I am focusing on improving my understanding of native CSS so I can identify when a project genuinely benefits from a framework versus when raw, lightweight CSS is the better architectural choice. Balancing these two approaches will make me a more versatile and efficient developer.

<small>AI Used for Grammar Corrections</small>