---
order: 2
title: Service desk wallboard
tagline: 'A live wall screen that shows which Jira support tickets are about to miss their deadline.'
summary: 'A live Jira wall screen: deadline countdowns, what needs attention, and team workload.'
when: '2026'
role: Designed and built it with Claude Code for our service delivery manager, then reworked it from her feedback
stack: [HTML, CSS, JavaScript, Jira REST API, Serverless function]
metrics:
  - { value: '1', label: 'HTML file, no build step' }
  - { value: '15 s', label: 'refresh interval' }
  - { value: '0', label: 'credentials in the browser' }
flowTitle: How data reaches the screen
flow:
  - { step: Jira, note: 'Tickets, deadlines and assignees for each client' }
  - { step: Proxy function, note: 'Holds the API token and exposes three small routes' }
  - { step: One HTML page, note: 'Fetches every 15 seconds and redraws in place' }
  - { step: The wall screen, note: 'Tiles, alerts, countdowns and workload at a glance' }
template: true
cover: /media/servicedesk-wallboard/board.webp
coverAlt: The live board of the template, with KPI tiles, a needs-attention feed, a panel per client and team workload
shots:
  - { src: /media/servicedesk-wallboard/stats.webp, alt: 'The all-time statistics tab' }
  - { src: /media/servicedesk-wallboard/phone.webp, alt: 'The board at phone width', tall: true }
repo: servicedesk-wallboard
demoPath: /servicedesk-wallboard/
---

## What it does

- A live countdown on every ticket's deadline, per client.
- A "needs attention" list, worst first.
- Team workload and all-time statistics.
- Refreshes every 15 seconds.

## How it was built

- One HTML file with plain JavaScript. No framework.
- A small serverless proxy holds the Jira token, so the browser never sees it.
- Built with our service delivery manager, from her feedback.
