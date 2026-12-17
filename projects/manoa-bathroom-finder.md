---
layout: project
type: project
image: img/manoa-bathroom-finder/landing.png
title: "Manoa Bathroom Finder"
date: 2026
published: true
labels:
- Next.js
- TypeScript
- React
- PostgreSQL
- Prisma
- Leaflet
summary: "A full-stack web application that helps the UH Mānoa community locate, compare, and review campus restrooms."
---

[Try Manoa Bathroom Finder](https://manoa-bathroom-finder.vercel.app/) **·** [Access the Source Code](https://github.com/manoa-bathroom-finder/manoa-bathroom-finder) **·** [Read More About the Project](https://manoa-bathroom-finder.github.io/)

Honestly, finding a decent restroom on campus can feel like a gamble. Before you walk across a building, you usually have no idea whether it is clean, crowded, accessible, open, or even stocked with soap and paper towels. Our web application, [Manoa Bathroom Finder](https://manoa-bathroom-finder.vercel.app/), is designed to take the guesswork out of that daily campus routine.

<img class="img-fluid d-block mx-auto my-3" style="max-width: 650px; width: 100%; height: auto;" src="../img/manoa-bathroom-finder/landing.png" alt="Manoa Bathroom Finder landing page">

Manoa Bathroom Finder helps students, staff, and visitors at UH Mānoa find and compare restrooms using both static details (building, floor, room number, restroom type, stall counts, renovation year, accessibility, amenities, and opening/closing hours) and crowdsourced insights like star ratings, written reviews, and quick live condition reports. I built this app alongside Haoshen Zheng, Kainalu Ishikawa, Mina Girgis, and Junhong Xiong for Software Engineering I (ICS 314) at UH Mānoa.

## My Contributions

My main contributions focused on the user-facing experience and project documentation. This included working on the landing page layout (`src/app/page.tsx`), structuring the interactive `/dashboard` workflow (keeping the main `/` route dedicated as a clean introduction), mocking up the administrator console layout, and helping update our Developer Guide and User Guide documentation so the team's GitHub Pages site stayed aligned with the live application.

## An Original Idea

The project started as a proposal for a UH Mānoa bathroom locator and tier list. For our early prototypes, we put together static HTML, CSS, and JavaScript mockups—`manoa-bathroom-finder-mockup.html` and `campus_bathroom_rating_reviews.html`—using sample browser data. They let us test out layouts for the directory, interactive map, ratings, live condition feed, and admin moderation queue before setting up a real database.

For Milestone 1 ([M1 Project board](https://github.com/orgs/manoa-bathroom-finder/projects/2)), we moved into the Next.js codebase and built a straightforward landing page ("Know before you go") introducing what users could look forward to: finding a restroom, checking ratings, and saving favorites. It was a simple foundation while the team worked out our shared data model and authentication setup.

## Refining Our Application

Across Milestones 2 and 3 ([M2](https://github.com/orgs/manoa-bathroom-finder/projects/5) and [M3 Project boards](https://github.com/orgs/manoa-bathroom-finder/projects/6)), we replaced local sample data with a shared **PostgreSQL** database managed through **Prisma**, separating static restroom records from variable community data. Modeling `Favorite`, `ConditionReport`, and `BathroomRequest` alongside our core restroom and review tables let users save favorites, post quick short-term condition updates without skewing overall star ratings, and propose new listings or hours corrections for admin approval.

<img class="img-fluid d-block mx-auto my-3" style="max-width: 650px; width: 100%; height: auto;" src="../img/manoa-bathroom-finder/map.png" alt="Manoa Bathroom Finder interactive campus map">

On the UI side, keeping the landing page intact while putting interactive user features strictly inside `/dashboard` made navigation cleaner. We also connected the **Leaflet** campus map pins to actual restroom listings (grouping multiple floors at shared building locations), added opening and closing hours alongside an admin-only **Edit Restroom** shortcut on detail pages, and refined our directory filters by building, floor, room, type, stall count, renovation year, accessibility, and recent condition reports.

## Team Effort

**Documentation:** Our team documented progress, milestones, the User Guide, and the Developer Guide on our dedicated [manoa-bathroom-finder.github.io](https://manoa-bathroom-finder.github.io/) site.

**Deployment:** We deployed the application on **Vercel** connected to a PostgreSQL database and Prisma migrations.

**Testing & CI:** We set up a **GitHub Actions** pipeline running ESLint, production builds, and **Playwright** end-to-end tests against a seeded database to verify pages and form submissions on commits.

## Reflection

Building Manoa Bathroom Finder gave me a realistic look at how a full-stack team project evolves from rough static mockups into a live, database-backed web app. Using Issue-Driven Project Management (IDPM), GitHub project boards, and effort tracking taught me how much smoother group work goes when every change is scoped into a clear issue and backed by repeatable setup and testing docs.

I also picked up hands-on experience with Next.js, TypeScript, React, Prisma, Auth.js, Leaflet, Vercel deployment, and Playwright end-to-end testing—plus gathering early community feedback (such as suggestions for GPS-based navigation and multi-condition live reports). Taking an everyday campus annoyance and turning it into something students can actually open and use was the most rewarding part of the semester. Thanks to my teammates for all the work they put into this project—check out Manoa Bathroom Finder!