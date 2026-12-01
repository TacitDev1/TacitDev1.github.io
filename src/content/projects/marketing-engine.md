---
order: 1
title: Marketing engine
tagline: 'An AI agent team that writes LinkedIn posts and blog articles. A person approves every piece before it goes out.'
summary: 'AI agents research, write and illustrate posts and articles. A person approves each one.'
when: July 2026 to now, in two iterations
role: Designed it, directed the build with Claude Code, shipped it and run it
stack: [React, Vite, Node, Express, Ollama, Claude Code, Headless Chrome, GA4]
metrics:
  - { value: '5', label: 'agents on a weekly rhythm' }
  - { value: '8/10', label: 'editor score a draft needs to pass' }
  - { value: '15', label: 'screens in one dashboard' }
  - { value: '0', label: 'pieces published without a human click' }
flowTitle: The loop
flowLoops: true
flow:
  - { step: Research, note: 'A queue of questions; the Researcher files findings into a wiki' }
  - { step: Plan, note: 'A daily session picks what to write from the week plan' }
  - { step: Draft, note: 'Writers produce posts and articles from verified facts' }
  - { step: Guardrails, note: 'Rules in code drop weak, invented or duplicate drafts' }
  - { step: Edit, note: 'The Editor rewrites or rejects, then scores the result' }
  - { step: Illustrate, note: 'The server draws a poster and a branded card for each post' }
  - { step: Approve, note: 'A person approves, sends back or drops it in the team chat' }
  - { step: Publish, note: 'Approved articles go to the website on set days' }
  - { step: Measure, note: 'Traffic and search results shape next week''s plan' }
template: true
cover: /media/marketing-engine/approvals.webp
coverAlt: 'Jarvis, the control room: a person approves, sends back or drops each draft the Editor agent passed'
shotsTitle: Every screen
shots:
  - { src: /media/marketing-engine/agents.webp, alt: 'Jarvis, Agents tab: the AI agent team, their schedules and their last runs' }
  - { src: /media/marketing-engine/feedback.webp, alt: 'Feedback: notes from the leadership team about the marketing, answered and marked done' }
  - { src: /media/marketing-engine/linkedin.webp, alt: 'LinkedIn Posts: drafts on-brand posts from a post type and a service; a person copies them to LinkedIn' }
  - { src: /media/marketing-engine/blog.webp, alt: 'Blogs: drafts a search-optimised article for a chosen target keyword' }
  - { src: /media/marketing-engine/images.webp, alt: 'Images: branded image cards for a post, kept in a gallery' }
  - { src: /media/marketing-engine/poster.webp, alt: 'ASCII poster: turns a post''s opening line into an animated poster for LinkedIn' }
  - { src: /media/marketing-engine/library.webp, alt: 'Library: every draft with its Editor score and status, to read, edit and approve' }
  - { src: /media/marketing-engine/schedule.webp, alt: 'Schedule: the publishing calendar, filled with the best draft for each slot' }
  - { src: /media/marketing-engine/seo.webp, alt: 'SEO: keyword research and Search Console data turned into a ranked content plan with briefs' }
  - { src: /media/marketing-engine/website.webp, alt: 'Website: the company site''s code, a live preview, a health check and publishing of approved blogs' }
  - { src: /media/marketing-engine/analytics.webp, alt: 'Analytics: website traffic from Google Analytics and search clicks from Search Console' }
  - { src: /media/marketing-engine/wiki-graph.webp, alt: 'Second Brain: the wiki the engine keeps for itself, shown as a graph of linked notes' }
  - { src: /media/marketing-engine/competitors.webp, alt: 'Competitors: profiles of rival firms and the gaps where the company can win' }
  - { src: /media/marketing-engine/connections.webp, alt: 'Connections: which data sources are connected' }
  - { src: /media/marketing-engine/usage.webp, alt: 'Token Usage: what the local models used, and what that would cost on a paid model' }
  - { src: /media/marketing-engine/settings.webp, alt: 'Settings: model and text-generation settings for administrators' }
repo: marketing-engine
demoPath: /marketing-engine/
---

## What it does

- Researches topics, drafts LinkedIn posts and blog articles, and draws the pictures for them.
- An Editor agent scores every draft. Only drafts scoring 8/10 or better reach a person.
- People approve, send back or drop each piece straight from the team chat.
- Approved blogs publish to the company website on schedule. LinkedIn posts are posted by a person.
- 15 screens: content, schedule, SEO, analytics, competitors and a research wiki.

## How it was built

- **Version 1:** local AI models (Ollama) on our own hardware, with content rules enforced in code.
- **Version 2:** a team of Claude Code agents on a weekly schedule: Researcher, Editor, SEO, Measurement and Strategist.
- Product videos come from my [offline video pipeline](/projects/offline-video-pipeline/).
