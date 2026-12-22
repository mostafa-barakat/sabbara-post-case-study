# Sabbara Post | Backend development case study

**Mostafa Barakat · Backend Developer · June – September 2026 · Team project**

Sabbara Post is an Arabic digital media platform that publishes reports, articles and podcasts. I worked on the Laravel backend, building REST APIs for content reporting and editorial review, connecting verification tools to external services and implementing role-based permissions.

[View the eight-page PDF](docs/Sabbara_Post_Backend_Development_Showcase.pdf) · [Visit Sabbara Post](https://sabbarapost.org/) · [Connect on LinkedIn](https://www.linkedin.com/in/mostafadbarakat/)

![Sabbara Post homepage with featured reporting and podcast episodes in Arabic](screenshots/Sabbara_Post_01_Platform_Overview.png)

## The engineering problem

Readers can see a verification label on a published article. Assessing a source or reviewing a verification result requires access to the admin dashboard. The backend needs to distinguish these activities even when they concern the same story.

My work focused on three questions. Who can perform an editorial action? How can an editorial tool request information from a third party? Which tasks need to finish before the API responds?

## My contribution

| Area | What I implemented |
| --- | --- |
| Access control | Authentication and role-based authorization in Laravel |
| Editorial workflows | REST endpoints supporting content reports, claim review and source assessment |
| Integrations | Middleware endpoints connecting editorial tools to external AI, fact-checking and news services |
| Repeated reads | Redis caching |
| Background processing | Queued email delivery with Laravel |

![Conceptual overview of my Laravel API work across access control, editorial workflows, caching and queues](diagrams/Sabbara_Post_02_Backend_Development_API_Architecture.png)

## Separating public information from editorial actions

The public tools page describes capabilities such as reverse image search, domain checks and editorial review. A visitor can learn what the tools do. Only authorized administrators can use the internal news verification and source assessment features.

![Public Arabic directory describing image verification, domain checks and editorial tools](screenshots/Sabbara_Post_03_Editorial_Verification_Tools.png)

For a protected action, authentication establishes who is making the request. Authorization determines whether that user’s role permits the action. I implemented these checks in the Laravel backend so access decisions do not depend on which controls the interface displays.

## Connecting editorial tools to external services

I built middleware endpoints that connected the Laravel application to OpenAI, Claude, Google Fact Check Tools and external news APIs. The diagram groups the integrations by purpose. Each branch represents a separate integration option.

![Conceptual map of Laravel middleware endpoints and external AI, fact-checking and news services](diagrams/Sabbara_Post_04_External_API_Integrations.png)

Consider a claim an editor wants to investigate. A fact-check search can surface earlier reviews, while a news search can provide reporting for comparison. A matching article alone cannot establish that the claim is accurate. The editorial team evaluates the evidence and decides what to publish.

The engineering trade-off is that a common API boundary gives the application one place to handle provider differences, while each integration still needs to account for the provider’s response format and availability.

## Deciding what belongs in the request

I used Laravel queues for email delivery and Redis for caching. These solve different timing problems.

![Two independent examples showing queued email delivery and a read served from a Redis cache hit](diagrams/cache-and-queue.png)

- **Email delivery.** A queue worker sends the email separately from the original request. Accepting a job confirms that it entered the queue. Successful delivery is a separate outcome.
- **Repeated reads.** On a cache hit, the application can reuse a stored result. For editorial data, freshness matters because a correction can change what readers should see. Cache lifetime and invalidation are important considerations for any frequently updated record.

The diagram illustrates these patterns without specifying production queue infrastructure, cache keys or expiration settings.

## What readers see

The public article page brings together the story, its verification status, multimedia and related coverage. It shows the reader-facing context for the backend work. The team developed the platform collaboratively.

![Public article page with a verification label, lead image and related stories](screenshots/Sabbara_Post_05_Digital_Content_Article_Details.png)

## Scope and confidentiality

This repository documents my contributions using public website screenshots and conceptual diagrams. The application source code and internal API documentation belong to the private team workspace. This case study excludes admin screenshots, Postman collections, credentials, private data and internal endpoint paths.

[Mostafa Barakat on GitHub](https://github.com/mostafa-barakat) · [LinkedIn](https://www.linkedin.com/in/mostafadbarakat/)
